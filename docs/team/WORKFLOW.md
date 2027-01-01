# 协作流程（任务卡 / 交接 / 分支）

## 1. 单次会话标准流程

```
PM 开任务卡 → 模型读 AGENTS.md 与 PROJECT_STATE.md → 复述范围与验收点 → PM 确认
  → 模型实现（只动 owned 目录）→ 本地跑测试/构建 → 更新 PROJECT_STATE → 写 handoff
  → 提交（T-xxx: 摘要）→ PM 验收合并
```

## 2. 任务卡模板（`docs/tasks/T-xxx.md`）

```markdown
# T-xxx 标题

- 负责人：ARCH | PLAT | CREA
- 前置依赖：T-yyy（可无）
- 范围（做什么 / 明确不做什么）：
- 涉及文件（限定目录）：
- 契约输入（引用 contracts 的哪个类型）：
- 验收标准（可执行）：
  - [ ] 命令 `pnpm test <path>` 通过
  - [ ] 外显行为：……
- 阻塞升级条件：
```

> 颗粒度硬约束：一张卡对应一次会话能完成的工作量（约 1 个功能点 + 对应测试）。做不到就拆卡。

## 3. 交接记录模板（`docs/handoff/YYYY-MM-DD-T-xxx.md`）

```markdown
# 交接 T-xxx

- 完成：做了什么（文件级）
- 验证：实际执行的命令与结果摘要
- 未完成 / 已知问题：
- 契约变更：无 | ADR-xxxx
- 给下一位的提示：容易踩的坑、未决假设
```

## 4. 分支与提交

- `main` 保护分支，禁止直推。
- 分支：`feat/T-xxx-slug`、`fix/T-xxx-slug`、`docs/T-xxx-slug`。
- 提交：`T-xxx: 摘要`；一次提交只做一件事。
- 合并前：CI 跑 `lint + typecheck + test`；由 PM 合并。

## 5. 冲突与返工处理

| 现象 | 处理 |
|---|---|
| 两个模型改了同一文件 | 立即停手，PM 回滚非 owner 的改动，补一张任务卡走正规流程 |
| 接口对不上 | 以 `packages/contracts/` 为准；无定义则开 ADR，不私下改 |
| 模型反复改不对 | 换负责人（同一任务由另一模型实现），原任务卡记录失败原因；这也是校准分工归属的输入 |
| 阻塞 | 写入 `PROJECT_STATE.md` 的"阻塞"栏并在 handoff 中写明，PM 处理 |

## 6. 验收检查清单（PM 用）

1. 只改了 owned 目录？
2. 验收命令真的跑过？输出可信？
3. 有没有硬编码密钥、写死模型分支？
4. 涉及信息隔离的逻辑是否有测试覆盖？
5. `PROJECT_STATE.md` 与 handoff 是否更新？
