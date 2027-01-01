# T-006 Provider 适配层

- 负责人：平台与运行时（PLAT）
- 前置依赖：T-001（契约类型）、ADR-0004
- 范围：`packages/providers`
  - `ModelProvider` 接口与 OpenAI 兼容基类；`deepseek`、`glm`、`hy` 三个适配器 + `mock` 假适配器
  - 能力位声明（jsonMode/tool/stream）、统一超时、重试（429/5xx/网络）、JSON 输出校验（zod）
  - 每次调用的请求/响应/usage/latency 落盘日志（脱敏）
  - 测试：对 `mock` 与本地 HTTP 桩的重试、超时、非法 JSON 处理
- 明确不做：不做对局编排（T-007）、不做额度预算逻辑（runtime 层）
- 开工前必须核实（写入任务卡末尾，不要猜）：
  - 三家模型 ID、baseURL、JSON mode 是否可用、是否支持 seed、限流
  - HY 接口形态（OpenAI 兼容 vs 腾讯云 SDK）
- 验收标准：
  - [ ] `mock` 适配器通过 schema 校验全流程测试
  - [ ] 用真实密钥（产品负责人（PM）本机 `.env`）各完成 1 次含 JSON mode 的调用并记录耗时与 token
  - [ ] 无密钥时场景（mock）可跑通，不因缺密钥报错中断测试
