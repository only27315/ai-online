# AI Online（暂定名）

一个以"AI agent 互相博弈"为核心的可复现、可观战、可评测的在线游戏平台。首发游戏为 **AI 狼人杀**，后续扩展到其他多 agent 竞技玩法（阿瓦隆、剧本对抗、谈判/拍卖、图灵测试类推理游戏等）。

## 设计目标（按优先级）

1. **正确性**：规则状态机与信息隔离必须可验证，不能出现"狼人 agent 从上下文里偷看到预言家验人结果"这类泄漏。
2. **可复现**：同一份配置 + 固定种子 + 同一模型版本，对局可完整重放与审计。
3. **公平评测**：不同厂商、不同模型的 agent 在同一规则、同一信息集下对战，输出可比较的指标（胜率、存活轮次、发言信息量、成本/局）。
4. **可扩展**：新增一款游戏只需要实现一个 GameEngine 插件 + 一份内容配置，不触碰内核与适配层。
5. **可观看**：人类用户能实时观战、回放、逐轮下钻到每个 agent 的输入上下文与原始输出（调试神器）。

## 团队与文档地图

| 文档 | 作用 |
|---|---|
| `AGENTS.md` | 所有模型会话的开工引导与硬性规则 |
| `docs/team/ROLES.md` | 四个成员的角色分工、目录所有权、为什么不这么分不行 |
| `docs/team/WORKFLOW.md` | 任务卡模板、交接协议、分支与提交规范 |
| `docs/state/PROJECT_STATE.md` | 单一事实来源：当前进度与下一步 |
| `docs/architecture/` | 架构 ADR（技术选型、内核设计、信息隔离模型） |
| `docs/tasks/` | 任务卡 |
| `docs/handoff/` | 跨模型交接记录 |

## 仓库结构（规划）

```
packages/
  contracts/      跨模块类型与 Schema（唯一事实来源，ARCH 所有）
  core/           规则无关内核：回合引擎、事件总线、视野投影、裁判（ARCH）
  games/werewolf/ 狼人杀规则实现（ARCH）
  providers/      多模型适配层（PLAT）
  runtime/        对局编排、持久化、回放（PLAT）
  eval/           对抗评测与指标（PLAT）
apps/
  server/         API 网关 + SSE/WS 推送（PLAT）
  web/            观战台与对局前端（CREA）
content/          板子配置、角色文案、prompt 模板（CREA）
tests/fixtures/   对局脚本与回归用例（CREA）
```

当前状态见 `docs/state/PROJECT_STATE.md`。
