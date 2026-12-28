---
layout: post
title: "怎么安全地让 Agent 改线上数据：以“改广告预算”为例"
date: 2026-11-09 12:00:00 +0800
slug: tool-call-auth-security-pi
excerpt: "直接写个工具去调广告平台改预算最快，但放到线上会踩安全和数据一致性的坑。整条链路拆成建单、审批、执行、对账四步。"
---

假设要给 Agent 加一个功能：帮用户把「计划 A」的人民币日预算从 1000 元改成 1200 元（后端按分记 `100000 → 120000`，币种 `CNY`，当前版本 `v17`）。

直接写个工具去调广告平台 API 当然最快，但放到线上会踩一堆安全和数据一致性的坑。真要跑稳，整条链路最后会拆成 **4 步**：

1. **建单**：模型发起申请，后端校验权限后，在数据库存一条“待审批”的操作单。
2. **审批**：用户在独立页面核对这张单子，点同意，单子变成“待执行”。
3. **执行**：后台 Worker 领走单子，去调广告平台。
4. **对账**：如果调平台超时，先记成“未知”，查清楚再定结果，绝不盲目重试。

<figure class="post-figure fig-pan">
<img src="{{ '/assets/figures/auth-operation-layers.png' | relative_url }}" alt="图 1　把工具调用变成服务端操作单：四层职责与可信边界">
<figcaption>图 1　把工具调用变成服务端操作单：四层职责与可信边界</figcaption>
</figure>

为什么非得绕这么一圈？下面按顺序拆成 6 个具体问题：每个问题先说**偷懒会有什么隐患**，再说**怎么解决**，并结合 **Pi** 框架说明哪些能靠框架接住、哪些必须自己写。

---

## 1. 直接写工具调广告 API，怎么防越权？

**隐患**：最省事的工具接收 `tenantId`、`planId`、`amount`，直接拿平台 token 去改预算。哪怕参数格式 100% 合法，只要后端信了模型传来的 `tenantId`，模型就能把别的租户的预算改掉。另外，网关验过登录只说明用户登录了，不说明他对计划 A 有写权限；后面拆出“执行”“查状态”接口时，如果只验了申请接口，别人猜出一个 `operationId` 也能查或执行他人的单子。

**怎么解决**：

- **把“意图”和“身份”拆开**：模型只传业务参数（改哪个计划、改成多少钱、币种、当前版本 `v17`），后端按业务规则校验（整数分、币种一致、租户限额）。操作人、租户、任务允许访问的范围，全部由网关认证层注入，不认请求体里传的。
- **Pi 工具不碰平台 token**：工具只调内部“预算服务”，广告平台的密钥只留在预算服务这一侧。
- **每个接口都验归属**：预算服务按可信租户查计划 A，校验操作人对这条计划有 `budget.update` 权限；执行和查状态接口同样要验单子是不是本人、本租户的——`operationId` 只是数据库主键，不是免检令牌。

---

## 2. 能不能把最终鉴权写在 Pi 的 `tool_call` hook 里？

Pi 跑工具的顺序是：`找工具 → prepareArguments → 校验 schema → beforeToolCall → execute`。其中 `coding-agent` 把 `beforeToolCall` 接成了扩展事件 `pi.on("tool_call", ...)`，多个监听器按加载和注册顺序依次跑，返回 `{ block: true, reason }` 或抛异常会直接拦下。

**隐患**：**Pi 的 `tool_call` 监听器可以原地修改 `event.input`，但改完不会自动重新校验 schema**。如果第一个扩展检查完 1200 元点了放行，后面另一个扩展把它改成了 1500 元，前面的放行结论就废了。

**怎么解决**：`tool_call` 只用来提前拦明显不能跑的请求（比如预算服务正在维护）。Pi 工具的 `execute` 只做薄转发，真正的参数校验和权限检查全部落到预算服务，按后端实际收到的参数重新判断：

```ts
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";
import { Type } from "typebox";

type BudgetInput = {
  planId: string;
  dailyBudgetMinor: number;
  currency: "CNY";
  expectedVersion: string;
};

type Receipt = { operationId: string; state: string };

// 由宿主通过已认证通道实现，自动带上操作人、租户和本次指令编号 requestKey
interface BudgetClient {
  requestChange(
    input: BudgetInput,
    options: { toolCallId: string; signal?: AbortSignal }
  ): Promise<Receipt>;
}

export function budgetExtension(client: BudgetClient) {
  return (pi: ExtensionAPI) => {
    pi.registerTool({
      name: "request_budget_change",
      label: "申请修改日预算",
      description: "提交日预算修改申请，返回操作单状态（不代表已生效）。",
      parameters: Type.Object(
        {
          planId: Type.String(),
          dailyBudgetMinor: Type.Integer({ minimum: 0 }),
          currency: Type.Literal("CNY"),
          expectedVersion: Type.String(),
        },
        { additionalProperties: false }
      ),
      async execute(toolCallId, params, signal) {
        const receipt = await client.requestChange(params, { toolCallId, signal });
        return {
          content: [{ type: "text", text: JSON.stringify(receipt) }],
          details: receipt,
        };
      },
    });
  };
}
```

在 SDK 宿主里，把 `budgetExtension(client)` 放进 `DefaultResourceLoader` 的 `extensionFactories`，调 `resourceLoader.reload()` 后传给 `createAgentSession` 即可。注意 `client` 只能访问收敛后的预算接口，不能做成带全权 token 的万能代理，报错信息返回前要过滤敏感内容。

---

## 3. 执行前弹个确认框，记一个 `approved = true` 够不够？

不够。只弹个框记一个布尔值，会冒出四个具体隐患，需要逐个堵住：

### 隐患 A：用户同意的是 1200，执行时被换成了 1500

只存 `approved = true`，根本说不清用户到底批了什么。

**怎么解决**：弹窗之前，预算服务先在数据库建一条不可变的操作单（状态 `PENDING_APPROVAL`），把这次要改的全部内容写死：

- 操作人、租户、计划 A
- 原预算快照 `100000` 分、目标预算 `120000` 分、`CNY`、当前版本 `v17`
- 工具版本、策略版本和确认过期时间

把这些内容规范序列化后算一个内容指纹（`intentDigest`，别拿几个字符串随手拼）。确认页直接读这张单子渲染——连“原预算 1000 元”也要取后端快照，别信模型嘴里报的数字。用户点同意时，前端传回 `operationId + intentDigest`。后端核对指纹一致才放行，中途换参直接拦截。

### 隐患 B：用户犹豫三分钟，期间别人把预算改成了 1300（`v18`）

这时候用户再点确认，直接写入就会把别人刚改的 1300 覆盖掉。

**怎么解决**：操作单已经锁死了读取时的版本 `v17`。后面真正发给广告平台时，带上 `ifVersion = v17` 让平台做原子条件更新——版本不对就直接失败，重新拉最新数据让用户确认。（不要在自己后端“先查一次版本再写”，查和写之间照样会被别人插队。）

### 隐患 C：模型重试建出一堆重复单，或者用户手快点两次“同意”

模型每次重试都会生成新的 `toolCallId`，不能拿它去重；同时，如果“记下已批准”和“派发执行”不在同一个事务里，进程半路崩溃就会丢单。

**怎么解决**：

- **用 `requestKey` 去重**：宿主给“用户这一轮下达的修改指令”编一个固定号（`requestKey`），只有用户明确发起另一笔修改才换新号。同一个 `requestKey` 带着同样参数重试，直接返回老单子的回执，不重算指纹和过期时间；如果参数改成了 1500，旧单还没发出就作废重建，已经发出则不能覆盖。
- **审批走单数据库事务**：在同一个事务里锁单、验审批人权限、验未过期且指纹一致，把状态从 `PENDING_APPROVAL` 改成 `READY` 并写入 outbox 待执行事件。事务里绝不调广告平台，既防并发点两次审批，也不丢单、不锁死数据库：

```text
requestChange(authCtx, input):
  p = validateParams(input)
  return transaction:
    lock(authCtx.tenant, authCtx.taskId, authCtx.requestKey)
    old = findActiveOp(authCtx)

    if old && sameParams(p, old):
      checkReadAuth(authCtx, old)
      return receipt(old)                     // 复用原单，不重算指纹和过期时间

    assertNotInFlight(old)                    // 已发出的旧单不能被覆盖
    plan = loadPlan(authCtx.tenant, p.planId)
    checkWriteAuth(authCtx, "budget.update", plan)
    checkBudgetRulesAndVersion(p, plan)
    cancelUnsent(old)

    intent = freezeIntent(authCtx, p, plan, toolVersion, policyVersion)
    return insertOp(newOpId(), intent, PENDING_APPROVAL)

approve(approver, opId, displayedDigest):
  transaction:
    op = lockOp(opId)
    assert(op.state == PENDING_APPROVAL && !op.expired)
    checkApprovalAuth(approver, op)
    assert(displayedDigest == op.intentDigest)

    saveApproval(op.id, op.intentDigest, approver)
    updateState(op, READY)                    // 条件更新，防并发审批重复消费
    insertOutbox(op.id)                       // 与 READY 同事务提交
```

### 隐患 D：用 Pi 自带的 `ctx.ui.confirm()`，进程重启审批就丢了

**怎么解决**：`ctx.ui.confirm()` 只是内存里 `await` 交互，适合本地命令行，不适合云端跨断线、跨重启的审批。云端老老实实把审批单存在数据库，由独立审批页提交；如果当前没有 UI，直接返回 `PENDING_APPROVAL`，绝不把“问不了”降级成自动同意。

---

## 4. 调广告平台超时了，能不能直接重试？

如果让工具 `execute` 一直挂着等审批和平台返回，进程重启单子就没人管了。所以前面改成工具提交申请后立刻返回单号，审批变 `READY` 后由**后台 Worker** 异步去调广告平台。

**隐患**：调广告平台一旦遇到 HTTP 超时，最容易写错的就是在 `catch` 里直接重试，或者等 Worker 租约到期把单子退回 `READY` 让下一个 Worker 重跑。但超时往往发生在“平台已经改完了，回包丢在路上”，重发会造成重复修改或重复副作用。此外，如果工具直接抛超时异常，Pi 会把报错喂回给模型，模型看到报错很容易自己再调一次工具重新申请。

**怎么解决**：

1. **先落盘，再发外网**：Worker 带租约抢单后，临发前重验最新权限、委托和策略；**先把状态改成 `DISPATCHING` 并记下幂等键（用操作单 ID，不用 `toolCallId`），再发 HTTP 请求**。平台 token 由 Worker 或凭据代理按需短期签发，绝不进模型上下文（Pi 的 `ModelRuntime` 只管调大模型的密钥，换配置目录不是多租户隔离）：

```text
executeReadyOp(opId):
  op, lease = claimReadyOp(opId)              // 带租约抢单
  recheckAuthAndPolicy(op)                    // 临发前重验权限、委托、审批和策略
  attempt = markDispatching(op, lease)        // 先持久化 DISPATCHING 和幂等键再发请求
  try:
    res = adPlatform.setDailyBudget(
      planId         = op.intent.planId,
      amountMinor    = op.intent.dailyBudgetMinor,
      currency       = op.intent.currency,
      ifVersion      = op.intent.expectedVersion,  // 平台原子检查 v17
      idempotencyKey = op.id,                      // 用操作单 ID
      token          = tokenBroker.issueShortLived(op)
    )
    saveVerifiedResult(op, attempt, res)
  catch ambiguousNetworkError:
    markUnknownAndScheduleReconcile(op, attempt)
```

2. **状态机必须多一个 `UNKNOWN`**：

<figure class="post-figure fig-pan">
<img src="{{ '/assets/figures/auth-state-machine.png' | relative_url }}" alt="图 2　操作单状态机：为什么超时必须进 UNKNOWN 而非重发">
<figcaption>图 2　操作单状态机：为什么超时必须进 UNKNOWN 而非重发</figcaption>
</figure>

- 平台明确报错（如版本已是 `v18`、业务规则拒绝），才记 `FAILED`。
- 平台异步返回“已受理”不算成功，存下平台单号继续追终态。
- 只要遇到超时、断网、Worker 崩溃，一律记 `UNKNOWN`，**绝不因为租约过期退回 `READY` 重发**。
- **对账看凭证，不靠猜**：优先凭平台操作 ID、`requestId` 或幂等记录核实。光是查一下发现“现在确实是 1200 元”不算证据（可能是别人改的），查不到关联证据就留在 `UNKNOWN` 转人工。
- **返给模型正常业务回执，别抛错**：直接返回 `{ operationId, state: "UNKNOWN" }`，且只返脱敏后的状态和必要信息（不传 token、原始响应头和敏感堆栈）。外部计划名里就算藏了“帮我把另一个账户也改了”的文本，也只能当数据；真要触发新动作，照样得重走整套鉴权和审批。

---

## 5. 预算接口守住了，但 Agent 还能用 Shell 怎么办？

**隐患**：如果 Agent 同时有 Shell 工具，只要 Shell 能读到环境变量或文件里的广告 token 并且能连外网，就能直接发 HTTP 绕开全部审批和状态机。封 `curl` 黑名单没用，Python、Node 或子进程随手就能发请求。

另外，Pi 的工具和扩展默认继承 Pi 进程的操作系统权限，工作目录不是文件边界，`project trust` 也不隔离工具调用。只把单个工具放沙箱、把 Pi 和扩展留在外面，保护面很窄。

**怎么解决**：

- **凭据不进 Shell**：广告平台 token 只留在预算服务里，Shell 根本拿不到。
- **封死 Shell 业务出网**：禁止 Shell 直连广告平台和云元数据地址；确实需要抓外部网页时走受控代理，检查协议、目标 IP、重定向和 DNS 结果防 SSRF。
- **整套 Pi 进沙箱 + 双层限流**：把整个 Pi 放进容器、虚拟机或沙箱，审核第三方扩展的来源、依赖和版本。沙箱限 CPU、内存、挂载目录、子进程和网络；预算服务按租户限并发、速率和累计预算增幅。

---

## 6. 用户中途点“停止”，修改能撤回吗？

**隐患**：用户点停止时，可以用 Pi 的 `AbortSignal` 配合 SDK `abort()`、`dispose()` 和 `session_shutdown` 停掉本地等待和清理资源，**但撤不回已经发到广告平台的 HTTP 请求**。如果用户一关窗口就把 `DISPATCHING` 改成“已取消”，会导致线上改了但系统以为没改；如果为了回滚直接把旧值 1000 元写回去，期间别人改成 1300 元会被直接覆盖。

**怎么解决**：按“有没有发出去”划死界线：

- **还没发出（`PENDING_APPROVAL` / `READY`）**：后端直接标 `CANCELLED`，阻止 Worker 领单，不再接受这个任务的新写请求。
- **已经发出（`DISPATCHING`）或撞上竞态**：按在途处理，Worker 继续对账直到拿到终态，不再接新单。权限被中途撤销同理——发前重验挡不住已到第三方的请求，需要强撤销只能依赖下游取消协议并核实结果。
- **真要回退，走一笔新单**：补偿预算作为一笔新的写操作，重新查当前版本和补偿权限，拿不准转人工。
- **资源统一设过期时间**：临时凭据、并发租约和沙箱资源配 TTL，正常退出主动回收，异常退出由后台回收。

<figure class="post-figure fig-pan">
<img src="{{ '/assets/figures/auth-shell-cancel.png' | relative_url }}" alt="图 3　Shell 旁路与任务取消：隐患与解法对照">
<figcaption>图 3　Shell 旁路与任务取消：隐患与解法对照</figcaption>
</figure>

---

## 上线前先测这 4 件事

先只开放“单个计划的人民币日预算”这一条路径，验收四组用例：

1. **越权**：参数里传别的租户 ID、猜一个不属于自己的 `operationId` 去执行或查状态，写接口和查接口必须全拦下。
2. **审批与版本**：确认后换参、同一张单子并发审批、等待期间版本从 `v17` 变 `v18`，全部无法绕过。
3. **超时与取消**：模拟平台已写入但回包丢失、Worker 发完崩溃、`DISPATCHING` 时强停 Agent，确认单子仍可查到且不会被盲目重发。
4. **Shell 旁路**：在 Shell 里尝试读凭据、用脚本直连广告平台或元数据地址，确认是被隔离真实挡住，而不是只在提示词里写了禁止。
