---
layout: post
title: "从五步 Agent Loop 演进到 Pi runLoop"
date: 2026-10-28 12:00:00 +0800
slug: pi-runloop
---

> 面试口述用。从一份能跑的五步循环出发，每次只加一个需求，收到 Pi 1.1.0 的 `runLoop`。
>
> 对照源码：`packages/agent/src/agent-loop.ts` 的 `runLoop`（约 L163–321），版本 **pi 1.1.0**。

> 协作底稿：你和 PIAgent的学习bot 都可以改这份文件。
>
> **2026-10-28 今日停点：** 已过 V0–V2（标志位内层、steering）；课上穿插厘清 `abort`/`signal`（run 级共享 B，不是外层传来的）；并加上「读代码前：三类状态 ABC」。V3–V5 文中有预写，**课上未细讲**——先读源码（`agent.ts` ~L512 创建 signal，`agent-loop.ts` L167 传入 runLoop）再继续。


---

## 开篇：业界一句话，我们怎么长成宿主

业界把 Agent Loop 收成一句：

> **LLM + tools in a loop**

模型说话、要工具就执行、把结果写回、再问模型，直到它不再要工具，或者预算用尽。

这句话够过面 1、面 2 的开场。虾皮面 3 会追问：你是只会画五个框，还是真写过宿主。他们抠的是控制面。跑着能不能插话，工具前有没有门禁，这一轮停了还有没有下一句在排队。

写法就一个：从一份能跑的五步伪代码出发，每一版只加一个需求，最后形状接近 Pi 的 `runLoop`。300 行源码不搬过来，留下面试时能画、能讲的骨架。

伪代码里的 `buildContext`，Pi 拆成 `prepareNextTurn` / `transformContext` / `convertToLlm` 这一类钩子。拼上下文、做压缩，是 Harness 的事，不是模型自己变聪明。这块约好以后再抠，这里先放过。

---

## 读代码前：三类状态（别猜共享变量）

只盯着 `while` 容易猜错共享变量。先分清状态落在哪一层。

### A. 内层调度变量（loop 自己 `let`，每圈改）

| 名字 | 作用 |
|---|---|
| `hasMoreToolCalls` | 还有没有工具要接着转 |
| `pendingMessages` | 本圈要先入 history 的插话 |
| `turn` / `MAX_TURNS` | 步数预算 |

### B. Run 级共享（一次 run 创建，整段 loop 共用）

| 名字 | 在哪 | 谁改、谁读 |
|---|---|---|
| `abortController` / `signal` | `agent.ts` 的 `activeRun`；传入 `runLoop`（约 L167） | UI 调 `abort()` 写入；`callModel` / 工具 / 钩子只读 |
| `currentContext`（含 messages） | `runLoop` 内 | 每圈 push assistant / tool / steering；钩子可换 context |
| `config` | `runLoop` 内 | `prepareNextTurn` / `prepareRequest` 可能换 model 等 |
| `newMessages` | `runLoop` 内 | 本次 run 新产生的消息；结束时 `agent_end` |
| `steeringQueue` / `followUpQueue` | `Agent` 实例上 | UI 入队；loop 经 `getSteeringMessages` / `getFollowUpMessages` 取出 |

`signal` 像急停开关，开跑时接上。它不写进内层 `while` 的条件。`aborted` 是 I/O 被掐断之后的 `stopReason`，不是模型自己说出的一个业务词。

### C. 回调（共享能力，不是共享数据）

`beforeToolCall`、`finishTurn`、`getSteeringMessages`、`getFollowUpMessages`… 挂在 `config` 上，loop 到点调用。

读的顺序：先看 B（这次 run 从哪来、取消令牌在谁手里），再看 A（`while` 怎么转），最后看 C（钩子）。

## V0 — 最简五步（可口述开场）

先写「会跑」的版本：没有 toolCalls 就 `return`。

```ts
async function agentLoop(task: string, tools: Tool[]) {
  let messages = [{ role: "user", content: task }]
  let turn = 0
  const MAX_TURNS = 20

  while (turn < MAX_TURNS) {
    turn++
    const context = await buildContext(messages, tools)
    const reply = await callModel(context)   // 先问模型；宿主不「选」工具
    messages.push(reply)                     // assistant 写进 history

    if (!reply.toolCalls?.length) {
      return reply                           // 没工具 → 整函数结束
    }

    for (const call of reply.toolCalls) {
      const result = await execute(call)
      messages.push({                        // tool 角色写回
        role: "tool",
        toolCallId: call.id,
        content: result,
      })
    }
    // 有工具 → 下一圈再 callModel；注意：下一圈不再 push 开局那条 user
  }
}
```

口述时带上这四件：

1. **先 `callModel`**：工具是模型输出里带的，宿主只校验/执行，不替模型「选」。
2. **assistant 先入 history**，再跑工具。
3. **结果用 `role: "tool"` 写回**（带上 `toolCallId`），否则下一圈模型对不上调用。
4. **停机**：无 `toolCalls`，或 `MAX_TURNS` 顶满。

这样已经能跑。下一拍要支持「跑着还能插话」时，`return` 会把整个函数掐死，连看一眼队列的机会都没有。

---

## V1 — 内层控制流：用标志位代替 `return`

这一版只改控制流，不加功能。跑起来暂时和 V0 一样。`hasMoreToolCalls` 变成假，表示这一层该停了，函数先不退出。形状开始像 Pi 的内层。

```ts
async function agentLoop(task: string, tools: Tool[]) {
  let messages = [{ role: "user", content: task }]
  let turn = 0
  const MAX_TURNS = 20

  // 内层：有 toolCalls 就继续（steering 下一步再加）
  let hasMoreToolCalls = true
  while (hasMoreToolCalls && turn < MAX_TURNS) {
    turn++
    const context = await buildContext(messages, tools)
    const reply = await callModel(context)
    messages.push(reply)

    if (!reply.toolCalls?.length) {
      hasMoreToolCalls = false   // ← 不再 return，只是本层该停了
    } else {
      for (const call of reply.toolCalls) {
        const result = await execute(call)
        messages.push({ role: "tool", toolCallId: call.id, content: result })
      }
      // hasMoreToolCalls 仍是 true，下一圈再问模型
    }
  }
  return messages.at(-1)
}
```

相对 V0，实质只改了一处：`return reply` 换成 `hasMoreToolCalls = false`，函数末尾再返回。

这一步是给 steering 留的。没有 toolCalls 时，队列里可能还有用户插话。直接 `return`，这句插话进不了当前轮。停的条件以后还能再加，不用一停就把函数退出去。

---

## V2 — 内层加 Steering

### 实际需求

Agent 还在转（等模型，或刚跑完工具、准备再问模型），用户突然插一句：「别查上月了，改成只要北京。」这句不能等整轮结束，要能插进**当前这轮**还没停的内层。

这就是 **steering（引导 / 打断）**：

| | Steering | Follow-up（后面 V5） |
|---|---|---|
| 何时消费 | **内层还在转** | **内层已经要停了** |
| 语义 | 改**当前轮**意图 | **下一意图**，本轮收束后再开 |
| 类比 Codex | 更像跑着还能「引导」 | 更像任务「排队」 |

同一句用户输入进哪条队列，看当时 Agent 还在不在转。还在转，就是改当前轮；已经停了，才是下一句。

### 机制：`await` 和检查点是两截

用户输入怎么插进来，和 TypeScript 的 `await` 有关，但只占一半：

1. **收集**：`await callModel` / `await execute` 时，当前 loop 让出事件循环；UI 回调仍能收键盘，把消息推进一个**队列**。
2. **插入**：loop 从 await 回来后，在你写的**检查点**主动调 `getSteeringMessages()`，把队列捞进 `messages`。

`await` 只是把事件循环让出去。队列里的消息要进下一轮，还得在检查点主动捞。没写这一步，字打进去了也到不了模型。

Java 里同一套更直白，就是多线程加一个线程安全队列：

```java
BlockingQueue<Message> steeringQueue = new LinkedBlockingQueue<>();
// 线程 A：用户一打字就 offer
// 线程 B：agent 循环只在两个检查点 drain / poll
```

语言不同，控制面还是那两个：队列，检查点。

### 为什么要两处捞？

用户可能落在两个不同空档：

1. **问模型前**：把已有的 `pending` 推进 history，再 `callModel`——否则模型还按旧意图答。
2. **工具跑完后再捞**：真正耗时的往往是 `execute`，用户多半在工具 I/O 时打字。这里漏了会出两种情况：
   - 后面还有 toolCalls：仍算 steering，但会先按错方向再调一次模型，晚半拍；
   - 已经没有 toolCalls：内层直接停。这句插话要么丢，要么被外层当成 follow-up。语义变了，变成停完再开，不再是改当前轮。

时间线：

```
callModel → execute（用户常在这里打字）→ ★再捞 → [下圈] 推进 history → callModel
```

### 代码（相对 V1，只加 steering）

```ts
async function agentLoop(task: string, tools: Tool[], config: {
  getSteeringMessages?: () => Promise<Message[]>
}) {
  let messages = [{ role: "user", content: task }]
  let turn = 0
  const MAX_TURNS = 20

  let hasMoreToolCalls = true
  let pendingMessages: Message[] = (await config.getSteeringMessages?.()) || []

  while ((hasMoreToolCalls || pendingMessages.length > 0) && turn < MAX_TURNS) {
    turn++

    // ★ 新：插话先入队，再问模型
    for (const msg of pendingMessages) {
      messages.push(msg)
    }
    pendingMessages = []

    const context = await buildContext(messages, tools)
    const reply = await callModel(context)
    messages.push(reply)

    if (!reply.toolCalls?.length) {
      hasMoreToolCalls = false
    } else {
      for (const call of reply.toolCalls) {
        const result = await execute(call)
        messages.push({ role: "tool", toolCallId: call.id, content: result })
      }
      hasMoreToolCalls = true
    }

    // ★ 新：工具跑完再捞一次（用户可能刚打完字）
    pendingMessages = (await config.getSteeringMessages?.()) || []
  }
  return messages.at(-1)
}
```

内层条件变成 `hasMoreToolCalls || pendingMessages.length > 0`。没有工具，也没有新插话，内层才停。到这里还没有外层 follow-up。

---

## V3 — `beforeToolCall` 门禁

### 实际需求

Data Agent 跑 SQL，不能模型说什么就 exec 什么。要有白名单、危险语句拦截、副作用门禁。工具不直接 `execute`。虾皮面 3 爱问的就是这块：Harness 和裸循环差在哪。

Pi 在真正执行前调 `beforeToolCall`。返回 `{ block: true, reason }` 就拦住。拦住了也要写回一条 `role: "tool"` 的结果，内容是错误或拒绝。跳过写回的话，模型那边还挂着一个没完成的 toolCall，下一圈对不齐。

### 只改执行那一小段

```ts
for (const call of reply.toolCalls) {
  // ★ 新：执行前门禁
  const gate = await config.beforeToolCall?.({ toolCall: call, messages })
  if (gate?.block) {
    messages.push({
      role: "tool",
      toolCallId: call.id,
      content: gate.reason || "Tool execution was blocked",
    })
    continue
  }

  const result = await execute(call)
  messages.push({ role: "tool", toolCallId: call.id, content: result })
}
```

其余循环和 steering 的检查点都不动。口述时带一句：宿主不替模型选工具，但可以在执行前 block，并且 tool 结果要写全。

---

## V4 — 停机控制面（abort / `finishTurn` 精简版）

### 实际需求

只靠 `MAX_TURNS` 太粗。线上还要这两件事：

- 模型报错 / 用户取消（`aborted`）→ 立刻收束，别假装还能再转；
- 业务侧明确说「这一轮结束了」（`finishTurn` → `end`），或「再给我一圈上下文-only」（`continue`）。

Pi 里：`stopReason === "error" | "aborted"` 会 `finishTurn` 后直接结束；正常走完一圈也会问 `finishTurn`，`action === "end"` 则退出。

### 在 V2/V3 骨架上只加停机

```ts
    const reply = await callModel(context)
    messages.push(reply)

    // ★ 新：错误 / 取消 → 本轮收束
    if (reply.stopReason === "error" || reply.stopReason === "aborted") {
      await config.finishTurn?.({ message: reply, messages })
      break
    }

    if (!reply.toolCalls?.length) {
      hasMoreToolCalls = false
    } else {
      // ... beforeToolCall + execute + tool 写回（同 V3）
      hasMoreToolCalls = true
    }

    // ★ 新：业务侧可强制 end / continue
    const decision = await config.finishTurn?.({ message: reply, messages })
    if (decision?.action === "end") break

    pendingMessages = (await config.getSteeringMessages?.()) || []
```

`MAX_TURNS` 可以留着当步数预算。真正用来停的是 abort 和 `finishTurn`。Pi 没有再套一层业务状态机。问「你怎么停」，讲这两个钩子就行。

---

## V5 — 外层 Follow-up

### 实际需求

内层停了，没有工具，也没有 steering。用户又发了一句：「刚才那个查完了，再帮我看下退货率。」这句不是改当前轮，是这一轮已经停干净，再开下一句。这就是 follow-up。

Pi 的形状是外层 `while (true)` 包住内层。内层自己停了以后调 `getFollowUpMessages()`。有消息就放进 `pendingMessages`，再进内层；没有就 `break`。

### 骨架（只看嵌套，细节沿用 V2–V4）

```ts
async function agentLoop(task: string, tools: Tool[], config: AgentLoopConfig) {
  let messages = [{ role: "user", content: task }]
  let turn = 0
  const MAX_TURNS = 20
  let pendingMessages: Message[] = (await config.getSteeringMessages?.()) || []

  // ★ 新：外层 — 本可停时，若有 follow-up 再吃一轮
  while (true) {
    let hasMoreToolCalls = true

    // 内层 — toolCalls + steering（V2–V4）
    while (
      (hasMoreToolCalls || pendingMessages.length > 0) &&
      turn < MAX_TURNS
    ) {
      turn++
      for (const msg of pendingMessages) messages.push(msg)
      pendingMessages = []

      const context = await buildContext(messages, tools)
      const reply = await callModel(context)
      messages.push(reply)

      if (reply.stopReason === "error" || reply.stopReason === "aborted") {
        await config.finishTurn?.({ message: reply, messages })
        return messages.at(-1)
      }

      if (!reply.toolCalls?.length) {
        hasMoreToolCalls = false
      } else {
        for (const call of reply.toolCalls) {
          const gate = await config.beforeToolCall?.({ toolCall: call, messages })
          if (gate?.block) {
            messages.push({
              role: "tool",
              toolCallId: call.id,
              content: gate.reason || "Tool execution was blocked",
            })
            continue
          }
          const result = await execute(call)
          messages.push({ role: "tool", toolCallId: call.id, content: result })
        }
        hasMoreToolCalls = true
      }

      const decision = await config.finishTurn?.({ message: reply, messages })
      if (decision?.action === "end") return messages.at(-1)

      pendingMessages = (await config.getSteeringMessages?.()) || []
    }

    // ★ 新：内层停了 → 看有没有 follow-up
    const followUp = (await config.getFollowUpMessages?.()) || []
    if (followUp.length > 0) {
      pendingMessages = followUp
      continue
    }
    break
  }

  return messages.at(-1)
}
```

steering 改当前轮。follow-up 等当前轮停干净再开。这层说不清，容易被听成只会 `while (true)` 调 API。

---

## 收口：对照 Pi `runLoop`

| 我们演进到的能力 | Pi 1.1.0 里的名字 |
|---|---|
| V0 五步：`callModel` + tool 写回 | `streamAssistantResponse` + tool result 入 history |
| V1 标志位内层 | 内层 `while (hasMoreToolCalls \|\| pendingMessages.length > 0)` |
| V2 steering 双检查点 | `getSteeringMessages`（圈末 poll；圈初推进 history） |
| V3 执行前门禁 | `beforeToolCall`（`block` 时仍写回错误 tool 结果） |
| V4 停机 | `stopReason` error/aborted；`finishTurn` → `end` / `continue` |
| V5 外层排队 | `getFollowUpMessages`；外层 `while (true)` |
| （加分，这篇没展开）执行策略 | `executeToolCalls` 默认可并行；`stopReason === "length"` 整批失败防截断参数 |
| （以后细抠）拼上下文 | `prepareNextTurn` → `prepareRequest`；另有 transform / convertToLlm 一类钩子 |

你代码里的 `buildContext`，对应的就是「拼上下文是 Harness 的事」。面试先把这句说清楚，细节留到下一篇。

### 口述收口（可直接用）

> 虾皮问 Agent Loop，业界就一句「LLM + tools in a loop」。我用五步讲上下文和停机，再用 Pi `runLoop` 的双层调度（steering / follow-up）和工具前的 `beforeToolCall`，说明宿主是自己写的，不是背了五个框。

---

## 学习日志

### 2026-10-28
- 课上：V0→V1→V2；澄清 steering 两处捞、队列+检查点、与 follow-up/Codex 差别。
- 课上：abort 两路（自然语言 vs AbortSignal）；`aborted` 是 I/O 被掐断的 `stopReason`，不是模型主动输出。
- 课上：`signal` 是 run 级共享（B），诞生 `agent.ts` ~L512，进 loop `agent-loop.ts` L167；不是内层 while 条件变量。
- 文稿：增加「读代码前：三类状态 ABC」。
- **今日停：** 先读源码再继续；外层 follow-up / V3–V5 细讲未开始。

## 文末 Checklist

| 版本 | 相对上一版，多了什么 |
|---|---|
| **V0** | 最简五步：`callModel` → assistant → execute → `role: tool`；无工具则 `return`；`MAX_TURNS` |
| **V1** | `hasMoreToolCalls` 标志位代替 `return`，行为不变，为插话留出口 |
| **V2** | `getSteeringMessages`；问模型前推进 pending；工具后再捞；内层条件含 pending |
| **V3** | `beforeToolCall` 可 block；拒绝也写回 tool 角色 |
| **V4** | error/aborted 收束；`finishTurn` 的 end/continue |
| **V5** | 外层 `while (true)` + `getFollowUpMessages`；双层调度成型 |

基于 **pi 1.1.0** 整理。源码入口：`packages/agent/src/agent-loop.ts` 的 `runLoop`（约 L163–321）。本地对照路径示例：`/workspace/pi/packages/agent/src/agent-loop.ts`。

下一步若继续啃，可以把 `buildContext` 拆成 Pi 的 context 钩子链，或者补上 `executeToolCalls` 的并行，以及 `length` 时整批失败。另开一篇，还是一次只加一个。
