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
| `docs/team/ROLES.md` | 岗位与成员分工、目录所有权、为什么这么兼 |
| `docs/team/WORKFLOW.md` | 任务卡模板、交接协议、分支与提交规范 |
| `docs/state/PROJECT_STATE.md` | 单一事实来源：当前进度与下一步 |
| `docs/planning/ROADMAP.md` | 开发优先级、执行顺序、阶段出口标准与调整触发条件 |
| `docs/architecture/` | 架构 ADR（技术选型、内核设计、信息隔离模型） |
| `docs/tasks/` | 任务卡 |
| `docs/handoff/` | 跨模型交接记录 |

## 仓库结构（规划）

```
packages/
  contracts/      跨模块类型与 Schema（唯一事实来源，架构师（ARCH）所有）
  core/           规则无关内核：回合引擎、事件总线、视野投影、裁判 — 架构师（ARCH）
  games/werewolf/ 狼人杀规则实现 — 架构师（ARCH）
  providers/      多模型适配层 — 后端工程师（BE）
  runtime/        对局编排、持久化、回放 — 后端工程师（BE）
  eval/           对抗评测与指标 — 后端工程师（BE）
apps/
  server/         API 网关 + SSE/WS 推送 — 后端工程师（BE）
  web/            观战台与对局前端 — 前端工程师（FE）
content/          板子配置、角色文案、prompt 模板 — 游戏策划（GD）
tests/fixtures/   对局脚本与回归用例 — 游戏策划（GD）
tests/gameplay/   玩法侧交叉测试（规则回归、隔离用例）— 游戏策划（GD）
tests/contract/   技术侧交叉测试（契约、接口、SSE）— 架构师（ARCH）
```

## 仓库

- 远端：https://github.com/only27315/ai-online.git（默认分支 `main`）
- 协作入口：先读 `AGENTS.md`，再按顺序读 `docs/state/PROJECT_STATE.md` 与对应任务卡
- 安装 / 类型检查 / 测试 / lint 命令待 T-003 骨架落地后补入本文件

## 岗位与成员

岗位按开发团队标准设置，一律写作「中文岗位名（英文代号）」，定义见 `docs/team/ROLES.md`：

| 岗位（代号） | 承担成员 | 主要负责 |
|---|---|---|
| 产品经理（PM） | 用户 | 范围、选型、验收、发布 |
| 架构师（ARCH） | DeepSeek V4.1 Flash | 契约、内核、规则、信息隔离 |
| 后端工程师（BE） | GLM 5.3 Flash | Provider 适配、运行时、服务端、评测、CI |
| 前端工程师（FE） | GLM 5.3 Flash | 观战台与对局前端、回放交互 |
| 游戏策划（GD） | HY4 Flash | 板子与文案、Prompt 模板、用例剧本 |
| 测试工程师（QA） | 兼岗：架构师（ARCH）技术侧交叉测试，游戏策划（GD）玩法侧交叉测试，产品经理（PM）最终验收；GLM 只做开发不承担测试 | 交叉测试套件、用例评审 |

当前状态见 `docs/state/PROJECT_STATE.md`。
