---
layout: post
title: "投放 Agent 里的 Prompt 是怎么加载的？"
date: 2026-12-10 20:00:00 +0800
slug: ad-agent-prompt-loading
excerpt: "小发的 Prompt 不是启动时读一个文件就完事。它沿着进程启动、打开会话、轮前 prepare、请求前 beforeRequest、发往厂商前 beforeProviderRequest 五个时机一层一层拼出来。"
---

做过生产级 Agent 的同学大概都踩过同一个坑：Prompt 刚写完时，就一个大字符串往请求里一塞，跑得挺欢；可一旦接进真实业务，需求立刻就长歪了——

- 刚改了一行提示词，或者往 System Prompt 里塞了个“今天日期”，模型厂商那边的 **Prompt Cache 就全碎了**，首字延迟和 Token 账单蹭蹭往上涨；
- 有的用户只做广告投放，有的用户还开了查数（Analytics）权限，**不该给的工具说明书不能乱塞给所有人**；
- 聊到一半需要带上“当前选中的投放卡片”或“用户的个人偏好”，甚至模型查数连续报错陷入死循环时，还得**在不污染历史消息的前提下把车刹住**。

在我们的广告投放 Agent（内部叫“小发”）里，Prompt 并不是“程序启动时读一个文件”就完事的，而是沿着 **进程启动 → 打开会话 → 轮前准备（`prepare`）→ 请求前（`beforeRequest`）→ 发往厂商前（`beforeProviderRequest`）** 这五个时机，一层一层拼出来的。

<figure class="post-figure">
<img src="{{ '/assets/figures/prompt-load-five-stages.png' | relative_url }}" alt="Prompt 从磁盘到模型 API 的 5 个时机">
<figcaption>Prompt 从磁盘到模型 API 的 5 个时机</figcaption>
</figure>

整套设计其实就围绕一件事：**哪些东西一旦定了就不能动（保 Cache），哪些东西得按人、按轮次动态拼（保灵活），这两者怎么井水不犯河水。**

---

## 第一棒：进程启动时锁死“静态基座”

打开代码库里的 `agent/` 目录，里面放着几份 Markdown，但真正会在运行时被读进内存的，只有白名单里的 3 个文件（定义在 `src/pi/runtime-md.ts` 的 `RUNTIME_FILES`）：

- `agent/system.md`：核心边界与硬规则
- `agent/collect-inputs.md`：投放输入怎么收集
- `agent/analytics.md`：查数问答怎么写 SQL、怎么核对口径

像同目录下的 `README.md` 这种给人看的说明文档，代码压根不会去碰。

在 `src/pi/registry.ts` 模块加载时，`loadRuntimeText()` 会把这 3 个文件同步读出来，去掉末尾多余空白，做两道硬检查：**不能为空，且单文件不能超过 32 KiB**。读完之后直接赋给三个模块级常量：`BOUNDARY_PROMPT`、`INPUTS_PROMPT`、`ANALYTICS_PROMPT`。

这里有个很反直觉、但故意为之的取舍：**运行期间不做热更新。**

只要进程没重启，这三段文本在内存里就是焊死的。这么干主要图三件事：

1. **保住模型厂商的 Prompt Cache**：前缀字节只要一个字不变，连续对话和不同用户的请求就能稳稳吃中厂商侧的缓存。
2. **发布前 Fail-Fast**：发布预检（`deploy-preflight`）和守护进程启动时，都会跑一遍 `runtimeDigests()`。万一打包漏了某个 `.md` 文件或者超了 32 KiB，在上线前就直接报错拦住，不会等到用户提问才炸。
3. **线上问题可追溯**：`runtimeDigests()` 会给每个文件算一个 8 位的 SHA-256 摘要，记进启动日志和每条会话的 Trace 里。排查线上 Case 时，一眼就能核对当时跑的到底是哪一版 Prompt。

顺便澄清一个容易混淆的细节：**`analytics.md` 在进程启动时确实会被读进内存常量，但这并不代表所有用户的 System Prompt 里都会带上它。** 真正决定谁能看到什么，要看下一棒。

---

## 第二棒：打开会话与 `prepare` 阶段 —— 用 `section` 搭积木

小发底层跑在 `pi-durable` 框架上。在 `pi-durable` 里，发给大模型的 System Prompt 不是一坨硬编码的字符串，而是由一个个叫 `section` 的积木按顺序拼出来的。

你可以把一个 `section` 理解成“完整 System Prompt 里的其中一段”，它本质上是个带名字的渲染器：`{ key, render, tag? }`。框架准备发请求时，会挨个调用这些 `render()`：

- 如果返回一段文字，默认会用 `` `<key>\n...\n</key>` `` 包起来再拼进去（方便模型看清段落边界）；如果注册时传了 `{ tag: false }`，就直接输出原文；
- 如果返回 `undefined`，这一段就直接跳过，不占地方。

小发在 `buildRegistry()` 里总共只注册了 **2 个扩展块、最多 5 个 `section`**：

<figure class="post-figure">
<img src="{{ '/assets/figures/prompt-load-sections-by-permission.png' | relative_url }}" alt="同一套代码，不同权限用户看到的 System Prompt">
<figcaption>同一套代码，不同权限用户看到的 System Prompt</figcaption>
</figure>

1. **`pgp` 扩展块（所有会话必装，2~3 块）**：
   - `boundary`（`tag: false`）：直接塞入 `agent/system.md`。
   - `inputs`（`tag: false`）：直接塞入 `agent/collect-inputs.md`。
   - `personal-preferences`（可选）：如果开启了个人偏好，会在每轮 `prepare` 阶段去读用户自己数据目录下的 `preferences.md`（限制 8 KiB 以内的 UTF-8 文本）。文件不存在就返回 `undefined` 跳过，存在就包在 `<personal-preferences>` 标签里拼上。
2. **`analytics` 扩展块（按权限安装，1~2 块）**：
   - 只有当这个用户被分配了查数工具（`analytics.length > 0`）时，才会安装这个扩展。
   - `analytics`（`tag: false`）：直接塞入 `agent/analytics.md`。
   - `wiki-table-directory`（可选）：如果配了表卡目录，就在 `<wiki-table-directory>` 里动态拼入当前可用的数据表摘要、产品包体列表和报表开放范围。

落盘方式也很有讲究。在每轮生成的 `prepare` 阶段，框架调用 `renderSections()` 算出当前最新的段落集合，再和会话历史里已经记录的 `sections` 做一次比对——**只把发生变化的段落增量写进持久日志（`pi.system` entry）**。这样既省存储，又能保证以后任意时刻重放（replay）这段会话时，还原出来的 System Prompt 和当时分毫不差。

万一某个动态 `section` 渲染时抛了异常，框架也不会让整轮对话挂掉，而是沿用该 `section` 上一次成功展示过的内容继续往下走。

---

## 第三棒：动态上下文不进 `section`，交给最后两个 Hook

讲到这里，你可能会问：既然 `section` 这么好用，那“每条消息的发送日期”、“用户右侧面板当前选中的投放卡片”，为什么不也做成 `section`？

原因很简单：**如果放进 `section`，这些每轮都在变的信息就会频繁触发 `pi.system` 更新，把好不容易保住的前缀缓存（Prompt Cache）打得稀碎。**

所以小发把这类瞬态上下文留到了真正发请求前的两个 Hook 上。先分清它们俩站的位置：

- **`beforeRequest`**：发生在 `request` 阶段。此时 `pi.system` 已经落盘，历史 `messages` 也从日志里读出来了。你可以在内存里临时修改这批 `messages`——小发的做法是用 `withText()` 往某条 `user` 消息或 `toolResult` 消息的末尾追加文字。**它只改内存，绝不写回持久日志。**
- **`beforeProviderRequest`**：发生在更靠后的最后一刻。框架已经把 `messages`、System Prompt、`tools` 定义和模型参数打包成了准备发 HTTP 请求的厂商格式 JSON（`payload`）。这个 Hook 让你在网络请求发出去之前，最后拧一下这个 JSON。

平时各干各的：`message-date` 靠 `beforeRequest` 给每条用户消息缀上北京时间日期，`active-review` 靠 `beforeRequest` 把当前选中卡片的事实塞到最后一条用户消息里。

**但最有意思的，是这两个 Hook 配合起来做“强制收口”。**

<figure class="post-figure">
<img src="{{ '/assets/figures/prompt-load-dual-hook.png' | relative_url }}" alt="双 Hook 协同收口：以“查数连续报错 3 次”为例">
<figcaption>双 Hook 协同收口：以“查数连续报错 3 次”为例</figcaption>
</figure>

举个线上的真实场景——查数死循环或触顶止损（`analyticsHooks`）：

模型写 SQL 查数时，偶尔会卡在某个字段报错上，改了又错、错了再改。小发在 `beforeRequest` 里盯住了两件事：要么本轮已经接近 `MAX_TURNS` 轮次上限（`MAX_TURNS = 12`），要么最近 3 次 `query_sql` 返回了一模一样的错误。

一旦撞线，两个 Hook 就开始打配合：

1. **`beforeRequest` 先“软引导”**：它把本轮已经查到的工具证据整理成纯文本简报，在末尾附上一句硬指令（`ANSWER_ONLY`）——告诉模型“本轮取证结束，请按已有证据给出最终答案，只有样本时写‘至少’或‘已核实’，没有证据直接说明缺项”。同时，它用 `api.memo('report-answer-only-' + turns, true)` 给这一轮打个记号。
2. **`beforeProviderRequest` 再“硬兜底”**：光靠文字劝模型停下来，有些模型还是会手痒继续发 tool call。所以到了发 HTTP 请求前的一刻，`beforeProviderRequest` 读到刚才那个 `api.memo` 标记，直接把 JSON `payload` 里的 `tools`、`tool_choice` 和 `parallel_tool_calls` 全部删掉。

这一下，模型在文字上知道自己该收尾了，在协议层也彻底没了工具可调，只能老老实实根据已有证据把答案写出来。而且因为状态记在 `api.memo` 里，哪怕中途中断重放，这一轮的收口行为也是完全确定的。

---

## 写在最后

回过头看，小发这套 Prompt 加载机制其实没有太多花哨的黑魔法，就是把三层边界划清楚：

- **不变的规则启动锁死**：用文件白名单、体积门禁和 SHA-256 指纹换确定性与 Prompt Cache；
- **按人按权限的变化交给 `section`**：模块化拼装、增量落盘，重放时不走样；
- **当轮的瞬态信息和刹车交给 Hook**：`beforeRequest` 负责把话说明白，`beforeProviderRequest` 负责在协议层兜底，绝不污染持久化对话历史。

下次再往 Agent 里塞一段新提示词之前，不妨先问自己一句：**它应该放在启动常量里、放进 `section` 里，还是放到发请求前的 Hook 里？** 想清楚这个问题，很多缓存失效和状态错乱的坑，在写代码前就已经避开了。
