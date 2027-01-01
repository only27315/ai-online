# ADR-0005 持久化、回放与实时观战

- 状态：proposed
- 日期：2027-01-01
- 记录人：架构与内核（ARCH）（实现归平台与运行时（PLAT））

## 决策

1. **表结构（SQLite / Drizzle）**：
   - `games`：`id`、`gameId` 用 `nanoid`、`boardId`、`seed`、`status`、`winner`、`createdAt`、`config`
   - `events`：`gameId`、`seq`、`type`、`payload`（json）、`createdAt`；`(gameId, seq)` 唯一，只追加（append-only）
   - `llm_calls`：`gameId`、`seq`、`seat`、`provider`、`model`、`request`、`response`、`usage`、`latencyMs`、`error`
2. **回放**：按 `seed + event 序列` 重算；不存中间状态快照（首版数据量小）。若重算结果与落库不一致则判为一致性 bug。
3. **实时观战**：`GET /api/games/:id/events?since=<seq>` 走 SSE，事件一经追加即推送；断线后凭 `since` 续传，不补推全量。
4. **API 最小集（首版）**：
   - `POST /api/games` 创建并启动一局（body：boardId、席位配置、seed 可选）
   - `GET /api/games/:id` 对局摘要与状态
   - `GET /api/games/:id/events` SSE 事件流（`since` 参数支持回放拉取）
   - `GET /api/games` 历史列表
5. **数据保留**：原始 prompt/响应体积大，保留最近 N 局（默认 200 局）明细，更早只留事件；由 `scripts/prune.ts` 处理。

## 不做（首版）

- 不做多用户实时协作与房间系统（由产品负责人（PM）决定是否进军 M4 之后）。
- 不做权限与账号；本机单用户。
- 不做对局中"人工接管席位"。
