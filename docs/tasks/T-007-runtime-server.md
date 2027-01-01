# T-007 对局运行时、持久化与服务端 API

- 负责人：平台与运行时（PLAT）
- 前置依赖：T-004、T-005、T-006、T-001
- 范围：
  - `packages/runtime`：对局编排循环（读 ViewContext → 并发调 provider → 校验动作 → 推进内核 → 追事件 → 推送）
  - 超时/默认动作、每局预算（token/费用）与中止标记
  - 持久化（Drizzle + SQLite，表结构按 ADR-0005）；事件只追加
  - `apps/server`：`POST /api/games`、`GET /api/games/:id`、`GET /api/games/:id/events?since=`（SSE）、`GET /api/games`
- 明确不做：不做前端页面、不做账号
- 验收标准：
  - [ ] 命令行/接口启动一局 8 人真模型对局并跑完，返回胜负与事件流
  - [ ] 断线重连 `since` 能续传；重启服务后仍可读历史
  - [ ] 同 `seed` 同配置重放一致
  - [ ] 单步超时与预算超限有明确状态，且不卡死其他对局
