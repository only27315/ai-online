# T-003 项目骨架与 CI

- 负责人：后端工程师（BE）（目录规范由架构师（ARCH）审）
- 前置依赖：ADR-0001 已定
- 范围：
  - `pnpm-workspace.yaml`、根 `package.json`、`tsconfig.base.json`（strict）
  - `apps/server`（Fastify 空壳 + `/health`）、`apps/web`（Vite + React 空壳）
  - `packages/contracts`、`packages/core`、`packages/providers`、`packages/runtime`、`packages/eval`、`packages/games/werewolf` 的包骨架与互相依赖声明
  - eslint（含禁止 `apps/providers` 以外硬编码模型名、禁止 `core` 引用 `runtime` 的规则）、`vitest` 配置、CI workflow
- 明确不做：不实现业务逻辑、不写契约类型内容（T-001 负责）、不接真实模型
- 验收标准：
  - [ ] `pnpm -r typecheck`、`pnpm -r test`、`pnpm lint` 全通过（可测试为 0 条但命令成功）
  - [ ] `apps/server` 启动后 `curl /health` 返回 200
  - [ ] CI 在 GitHub 上跑通（产品负责人（PO）建仓库后验证）
  - [ ] `better-sqlite3` 在本机 Windows 安装成功并跑通一条读写验证（脚本或自测，结果附 handoff）；失败则按 ADR-0001 降级方案补 ADR
