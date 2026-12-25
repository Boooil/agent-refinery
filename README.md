# agent-refinery

三个可以独立安装的 Agent Skills，分别帮你把需求说清楚、用运行结果检验代码，以及删掉中英文文稿里的套话。

> **原作者** · [Lauren Tan（@poteto）](https://github.com/poteto)  
> **上游仓库** · [cursor/plugins](https://github.com/cursor/plugins) 中的 [pstack](https://github.com/cursor/plugins/tree/main/pstack)  
> 本仓库是独立维护的中文改编版。主要改动包括拆分 Cursor 插件依赖、为 Interrogate 适配 T3 Code 的跨模型委派，以及为 Unslop 增加中文编辑规则。

## 选哪个 Skill？

| 你的问题 | 使用 | 你会得到 |
| --- | --- | --- |
| “我知道想做什么，但不知道专业上叫什么。” | [Reframe](./reframe/SKILL.md) | 关键术语、可查证的参考资料和一段可直接复用的需求 |
| “这次改动真的满足需求吗？” | [Interrogate](./interrogate/SKILL.md) | 经过复验的问题、复现命令、预期与实际输出，以及未覆盖的范围 |
| “这段文案读起来像模板，能说得具体些吗？” | [Unslop](./unslop/SKILL.md) | 保留事实、语气和技术细节的中英文改稿 |

## 安装

下载并解压仓库，按需复制 `reframe/`、`interrogate/` 或 `unslop/` 整个目录。保留目录里的 `SKILL.md` 和 `agents/`，避免多个同名文件相互覆盖。

| 使用环境 | 安装位置 |
| --- | --- |
| Codex | 用户级目录 `~/.agents/skills/`，或项目内的 `.agents/skills/` |
| Antigravity | 用户级目录 `~/.gemini/antigravity/skills/`，或使用当前版本的项目级 Skills 目录 |
| T3 Code | 安装到发起任务的父线程所用 Agent 能读取的 Skills 目录。跨模型审查还需要父线程能调用 T3 的委派工具。 |

例如，安装到 Codex 后，文件路径应为 `~/.agents/skills/reframe/SKILL.md`。打开新会话，在技能列表中确认名称。Codex 中可输入 `$reframe`。其他客户端可在技能选择器中点名调用，支持斜杠命令时也可用 `/reframe`。

## 使用示例

下面用同一个功能演示三个 Skill。每个示例都能单独使用。

### Reframe · 把“记住用户”写成可验收的需求

```text
$reframe 我希望聊天助手能记住用户的偏好。
用户改口后，助手应该采用最新偏好。请帮我找出还没说清楚的地方。
```

Reframe 会先区分“保存用户明确设置的偏好”和“从历史对话中检索相关片段”。这会直接影响验收方式。例如，用户先说“默认用英文”，后来改成“默认用中文”，新会话里的第一条回复应该用哪种语言？

### Interrogate · 指定不同的审查模型

```text
/interrogate 审查当前分支和未提交的改动，重点检查用户更新偏好后，
新会话是否仍会使用旧值。请用以下组合独立审查，只报告问题，不修改代码。

- antigravity 的 gemini-neon-high，1 位
- codex 的 gpt-6.3-astra，2 位
```

这份请求会展开为 **3 个独立审查任务**。也可以只指定一位、重复使用同一模型，或明确授权 Agent 自行选择。Skill 不设固定的 harness、模型名单或人数上限。可用模型、权限和并发量由运行环境决定。

示例中的模型名仅用于演示。T3 Code 用户可以在输入框里键入 `@` 选择模型。若名称存在歧义、实例不可用或参数不兼容，Interrogate 会先说明具体问题，等你选择后再派发。

**如何读审查报告**

- 先看审查范围。T3 的独立 worktree 默认从父线程所在提交创建。若未提交的改动无法同步，报告会列出缺失的范围。
- 再看实际执行情况。报告区分请求模型和提供方回报的执行模型。提供方没有回报时会明确标注。
- 最后看复现证据。即便只有一位审查者发现问题，只要父线程能复现且行为违反预期，就会保留。没有完成的复验会单独列出。

跨模型委派依赖 [T3 Code 的子代理机制](https://github.com/pingdotgg/t3code/blob/main/docs/user/subagents.md)。独立运行 Codex 或 Antigravity 时，可用能力取决于该客户端。缺少委派工具时，Skill 会列出未派发的任务。当前版本已完成文件格式校验，跨模型委派尚未经过端到端实测。

### Unslop · 把产品介绍改成具体行为

```text
$unslop 改写下面这句发布说明。保留“计划”这个时间状态，不要增加承诺。

我们计划通过引入先进的记忆机制，全方位赋能用户，
让用户在新会话中也能继续使用上次设置的语言。
```

可能的改稿：

> 我们计划让新会话沿用用户上次设置的语言。

## 上游来源与许可

感谢 [Lauren Tan（@poteto）](https://github.com/poteto) 创建并开源 pstack。作者信息可在 [pstack 插件清单](https://github.com/cursor/plugins/blob/main/pstack/.cursor-plugin/plugin.json) 中核对。

| 本仓库 | 上游原始文件 |
| --- | --- |
| [Reframe](./reframe/SKILL.md) | [pstack/skills/reframe/SKILL.md](https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md) |
| [Interrogate](./interrogate/SKILL.md) | [pstack/skills/interrogate/SKILL.md](https://github.com/cursor/plugins/blob/main/pstack/skills/interrogate/SKILL.md) |
| [Unslop](./unslop/SKILL.md) | [pstack/skills/unslop/SKILL.md](https://github.com/cursor/plugins/blob/main/pstack/skills/unslop/SKILL.md) |

上游 pstack 采用 [MIT 许可证](https://github.com/cursor/plugins/blob/main/pstack/LICENSE)。本仓库保留原始版权声明及许可全文，见 [LICENSE](./LICENSE)。

Copyright (c) 2026 Lauren Tan
