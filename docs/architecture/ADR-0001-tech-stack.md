# ADR-0001 技术栈与运行形态

- 状态：**accepted**
- 日期：2027-01-01
- 决策人：产品负责人（PM）（用户）；记录人：架构与内核（ARCH）

## 决策

| 议题 | 决策 |
|---|---|
| 仓库与语言 | TypeScript（strict）+ pnpm workspace 单仓 |
| 运行形态 | 单仓内两个独立应用：`apps/server` 长驻 Node 进程、`apps/web` 前端；通过 `packages/contracts` 共享类型 |
| 前端 | Vite + React + TypeScript（观战台，静态构建） |
| 服务端 | Node 20 LTS + Fastify（REST + SSE） |
| 持久化 | SQLite（better-sqlite3）+ Drizzle ORM；原始调用日志落本地文件 |
| 模型输出约束 | zod 定义 schema；优先各家原生 JSON mode / tool，不支持则解析 + 有限重试 |
| 密钥 | 本机 `.env` 注入，不入库、不建用户体系 |
| 质量门禁 | eslint + `tsc --noEmit` + vitest；CI 三件套必过 |

## 理由

1. 事件流同时被引擎、存储、前端消费，一份类型三端复用，避免 schema 漂移。
2. 多模型 SDK/OpenAI 兼容端点均有 TS 接入方式，适配层成本低。
3. SSE 流式推送观战事件，Node 长驻进程天然适配；若塞进 serverless 函数，长时对局与常驻状态会受限。
4. 单机 SQLite 零运维即可跑通；需要上线再换 Postgres，仅替换 Drizzle 驱动与迁移配置。

## 被否决的选项与代价

- Next.js 全栈一体：开发省一个进程，但长时对局编排与 serverless 部署冲突，且首版不需要 SSR。
- Python (FastAPI) 后端：数值实验更顺手，但类型需写两套、契约漂移风险高。
- 本次未选的代价：前端需自己处理后端地址与跨域；上线时要额外配置反代把 `/api` 与 `/events` 指向 server。

## 需在 T-003 骨架中验证的风险

- Windows 本机 `better-sqlite3` 需预编译二进制可用；若安装失败，降级 `node:sqlite`（Node 22+）或 `libsql`，届时补 ADR。
