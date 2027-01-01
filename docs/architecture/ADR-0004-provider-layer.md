# ADR-0004 模型适配层（Provider）与调用治理

- 状态：proposed（待 T-006 实现验证）
- 日期：2027-01-01
- 记录人：架构与内核（ARCH）（实现归平台与运行时（PLAT））

## 问题

同一对局要混编 DeepSeek / GLM / HY 等多家模型，各家在请求格式、JSON mode、流式、错误码、限流、计费上都不一致。若把差异散落在游戏逻辑里，换模型就要改规则代码。

## 决策

1. **唯一接口**：
   ```ts
   interface ModelProvider {
     readonly id: string;                 // 'deepseek' | 'glm' | 'hy' | 'mock'
     readonly caps: ProviderCaps;         // jsonMode / tool / stream 能力位
     complete(req: CompletionRequest): Promise<CompletionResult>;
   }
   ```
   `CompletionRequest` 只含：`model`、`messages`、`responseSchema`（zod 推导的 JSON Schema）、`temperature`、`maxTokens`、`timeoutMs`、`seed`（若支持）。
   `CompletionResult` 只含：`text`、`parsed`（按 schema 校验后的值，可能为 null）、`usage`（token 与费用估算）、`latencyMs`、`raw`。
2. **实现方式**：一个 OpenAI 兼容基类（DeepSeek、GLM 多数端点兼容），HY 单独适配（按实际 API 文档），另加 `mock` provider 用于无密钥测试。厂商差异只允许出现在 `packages/providers/`。
3. **禁止模型分支进游戏逻辑**：`packages/core`、`packages/games` 不得出现 `if (provider === ...)`；席位差异通过 `content/boards/*.yaml` 配置传入。
4. **调用治理（全部在 provider 或 runtime 层）**：
   - 重试：仅 429/5xx/网络超时，指数退避，上限 2 次，总时长入预算
   - 解析失败：带报错信息重试一次，仍失败则返回 `parsed: null`，由 runtime 记录 `invalid_action` 并走默认动作
   - 预算：每局 token/费用上限与每步超时，超限终止并标记 `aborted_budget`
   - 日志：每次请求与响应原文落盘（脱敏，不存密钥），带 `gameId`、`seq`、`seat`
5. **成本计量是硬要求**：结果必须带 usage，评测报告按"每局成本 / 每有效动作成本"输出。

## 待定（T-006 开工前由平台与运行时（PLAT）核实，勿凭记忆写）

- 三家 provider 实际可用的模型 ID、baseURL、JSON mode 开关、是否支持 seed、并发与 RPM 限额。
- 混元（HY）是否走 OpenAI 兼容端点还是腾讯云 SDK；决定基类是否够用。
