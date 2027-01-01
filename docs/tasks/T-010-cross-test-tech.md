# T-010 技术侧交叉测试套件

- 负责人：架构师（ARCH）（兼 QA 技术侧交叉测试）
- 前置依赖：T-001、T-003；测试对象随 T-006 / T-007 逐卡补齐
- 范围（`tests/contract/`、`tests/integration/`）：
  - 契约合规：Provider 输出必须经 zod 校验 + 动作白名单；`AgentAdapter.act` 只接受 `ViewContext`（类型层 + 运行时断言）
  - Provider 治理：mock / HTTP 桩覆盖 429 重试、超时、非法 JSON 降级为默认动作、预算中止
  - 运行时与服务端集成：SSE `since` 续传、断线重连、事件只追加、同 seed 事件重算一致
  - 端到端假玩家对局：不经真实模型，验证 `server → runtime → core` 全链路
- 明确不做：
  - 不写 `core/`、`games/werewolf/` 的规则与隔离验收用例 —— 那是游戏策划（GD）T-011 的职责，避免自测
  - 不改被测模块源码；发现问题写缺陷单，owner 修复后由本人复测
- 验收标准：
  - [ ] `tests/contract/`、`tests/integration/` 在 CI 跑通
  - [ ] 任一用例失败可复现（给出精确命令）
  - [ ] 缺陷单登记到对应任务卡 handoff（或 `docs/issues/`），含复测记录
  - [ ] 结论写入 `docs/handoff/`：通过 / 未通过项、覆盖范围
