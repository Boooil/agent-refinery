---
name: interrogate
description: "仅在用户明确调用 /interrogate、$interrogate 或点名执行 Interrogate 时，对代码、设计和计划做独立审查与运行复验。支持 T3 Code 跨提供方委派、自选模型和人数。安装、介绍或讨论技能时不派发。"
---

# Interrogate

使用用户的语言。只审查和报告，不修复产品代码，不提交或合并。父线程负责组织和复验，不占审查名额。审查者独立寻找违反用户预期的实际行为。每个结论都需要运行证据和独立复验。

## 1. 读取审查请求

接受自然语言、T3 输入框选中的模型提及以及可选清单。例如：

```text
/interrogate 审查当前分支。用 antigravity 的 gemini-neon-high 和 codex 的 gpt-6.3-astra 各一位。
```

```yaml
reviewers:
  - harness: antigravity
    model: gemini-neon-high
    count: 1
  - harness: codex
    model: gpt-6.3-astra
    count: 1
```

清单是用户输入约定。不要把 reviewers、harness 或 count 直接发给 T3。可指定 providerInstanceId、options 和 environmentId。每条按 count 展开，默认一位。支持单人、同模型多份、混用任意可用提供方和任意正整数人数。保留重复条目。并发限制仅影响分批。不要将本例作为默认配置。

明确指定优先。用户只写「当前模型」时遵循父线程继承信息。用户授权自动选择时，按指定人数从可派发组合中选择，优先多样性。人数或人选缺失且没有授权代选时，先查能力，再一次性询问缺失项。用户给出的总数和明细冲突时先澄清。

## 2. 在 T3 Code 内解析模型

跨提供方使用 T3 官方委派子线程。先确认当前会话可调用相应工具，兼容客户端附加的命名空间。不要仅凭机器安装了 t3 就假设具有这些工具。输入框可用官方的 `@模型名` 或 `@模型名:提供方` 选择提示，如 `@opus:opencode`。模型提及指示委派目标，保持父线程模型不变。

1. 调用 `orchestrator_capabilities({})`。若用户明确指定已链接的其他环境，在对应查询中传 environmentId。检查 providers 中每项的 driverKind、displayName、providerInstanceId、canRunChildTask、跨提供方时的 canRunCrossProviderChildTask 以及 constraints。不要维护固定的 harness 枚举。
2. 首次返回的是短列表。模型不在其中时，用 `orchestrator_capabilities({"search":"gemini-neon-high"})` 这种形式检索实际请求的 ID 或名称。必要时缩短为模型族以发现标签，再用更精确的值消除 omittedModels 截断。目录显然过期时才用 refresh。没有命中不能直接推断模型不存在。
3. 将用户的 harness 匹配到具体实例。优先明确指定的实例和精确 models[].id，再看官方标签和明确的选择器信息。多个实例或解释同时匹配时列出差异。只将已确认的实例 ID 写入 target.providerInstanceId，模型 ID 写入 target.model。当前模型参照 inheritedProviderInstanceId、inheritedModel、inheritedOptions，继承信息不明确时不要猜测。
4. 保留连字符、斜杠、大小写与后缀。先按完整 ID 查找。若仅发现类似的基础模型与独立 high 选项，展示候选 ID 和选项组合，待用户确认。按该模型 options 中的 id 和 values 生成 target.options，禁止把所有模型的推理强度都写成同一字段。省略选项可能继承已有设置，空对象清除选项。
5. 派发前核对整份清单，简述解析出的实例、模型、选项、数量和批次。匹配明确时直接执行。无法匹配、超出权限或组合不支持时，说明具体阻塞并请用户选择。不得悄悄换模型、减少人数或改为本地原生子代理。

## 3. 固定审查对象

从原始要求、提交信息、文档或测试提炼可观察的预期行为。优先用户指定的文件、提交区间或设计版本。未指定时，审查当前分支与已确认目标分支的 merge base 到当前工作区的变更，含暂存、未暂存及相关新文件。基线或关键预期不明确时先澄清。

记录基线、HEAD、范围和必要的内容校验值。所有审查者使用同一版本。官方 worktree 从父线程所在提交创建，未提交的改动不会随之复制。

- 已提交代码直接在独立 worktree 核对 HEAD 与目标版本。不同版本须先在隔离副本还原目标。
- 含本地修改时，可在所有本地子线程可读的临时目录保存限定范围的 `git diff --binary HEAD -- <路径>` 补丁，另存相关未跟踪文件与清单。保持补丁原始字节，排除凭据和无关内容。将可读位置及校验信息随任务传给子线程，要求仅在各自副本中核验、应用并比对，覆盖删除和重命名。不得修改父工作区或索引。
- 对远端或路径不可共享的任务，先确认目标环境拥有相同快照。不得自行上传代码。无法还原时报告缺口，不得只审 HEAD 却声称覆盖了本地修改。

## 4. 派发与接收结果

对每位审查者分别调用一次 `delegate_task`。以下 JSON 展示字段关系，实际调用前替换示意值并填入完整任务。模型选项仅在需要时添加到 target。跨机器时将用户指定的 environmentId 写入 target。

```json
{
  "role": "review",
  "mode": "async",
  "isolation": "worktree",
  "target": {
    "providerInstanceId": "INSTANCE_FROM_CATALOG",
    "model": "MODEL_ID_FROM_CATALOG"
  },
  "task": "审查目标、行为预期、基线、快照位置和校验步骤、复现要求与返回格式"
}
```

子线程不继承父对话。每次在 task 内写全必要信息，不放密钥、其他审查者意见或开发者的推理过程。默认覆盖同一范围，用户明确分工时遵循分工。附上以下审查指令：

> 在隔离副本中确认快照一致。对真实实现运行最小测试、脚本或命令，找出实际行为与预期的偏差。设计方案可用最小原型或现有实现检验假设，说明证据边界。只在自己的副本内生成临时测试。每项返回位置、预期依据、环境、可重建的测试材料、完整命令、退出码、实际输出、预期输出和影响。允许零发现。列出已测范围及无法执行的检查。禁止修复、提交和继续委派。

- 按可用并发量启动各批。保存每项 taskId、childThreadId 或 remoteChild，以及请求的路由。默认使用 async，等待完成通知唤醒父线程。不要轮询仍在运行的任务。若使用 wait，单次等待最长 45 秒，超时不会取消任务，不重复派发。
- 收到完成通知后，若结果尚未交付，以 `task_status({"taskId":"实际任务ID"})` 读取 summary 并保存，读取会标记已交付。workState 为 waiting_for_children 时继续等待。遇到 hasPendingQuestion 或 pendingApproval，处理明确可答的问题或转交用户，不能绕过审批。仅在用户取消或明确需要停止本次任务时对相应 taskId 用 task_cancel。
- 区分 completed、failed、cancelled 和 interrupted。检查返回的 providerInstanceId、model、options 和 executedModel。后者可能与请求值不同或为空。为空时标记“实际模型未回报”，不虚构确认。有实质不符时单列，不将该结果计入原定模型的完成数。

## 5. 复验与报告

父线程在相同版本的干净隔离副本中检查并重跑每条复现。先检查命令和测试材料，避免生产环境、外部写入和破坏性操作。用基线对照区分既有问题、环境异常与本次回归。相同根因合并，保留所有发现者。只要能独立重现且违反预期，单人发现也成立。多数意见不能代替复验。

报告包含目标与快照、请求及实际执行的模型与数量、各线程状态、确认的问题和逐项复现证据、各席排除数量及原因、未覆盖范围。输出脱敏。只清理自己创建且不再需要的临时材料。全部完成且无确认项时写“未发现经复验确认的问题”。缺席、复验阻塞或范围不全时标明“审查未完成”并解释缺口。

## 非 T3 会话

在独立 Codex、Antigravity 或其他宿主中，仅使用现场可用且能满足指定路由和隔离要求的原生工具。缺少能力时列出未派发的任务及可复制的审查指令，不能模拟多线程结果。用户明确同意单会话审查后才切换到该方式。

## 依据

T3 委派机制按官方 [子代理文档](https://github.com/pingdotgg/t3code/blob/7be237cedb2ef6521166def39c121aacb1b104b3/docs/user/subagents.md)、[v0.1.17 工具定义](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/server/src/mcp/toolkits/orchestrator/tools.ts) 和 [v0.1.17 参数与返回值](https://github.com/pingdotgg/t3code/blob/v0.1.17/packages/contracts/src/orchestratorMcp.ts) 编写。版本差异以当前会话实际工具定义为准。审查方法参考 [Cursor pstack Interrogate](https://github.com/cursor/plugins/tree/main/pstack/skills/interrogate)。人数展开、快照同步和独立复验是本技能的工作流程。
