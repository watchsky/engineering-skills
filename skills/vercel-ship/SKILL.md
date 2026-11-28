---
name: vercel-ship
description: 发布当前分支到 Vercel 生产环境：通过前置门禁后合并到 main，触发 production 部署并验证。当用户说"vercel 发布"、"部署到生产"、"上线到 vercel"、"合并 main 并发布"、"vercel ship" 时使用。不改业务代码、不修 bug、不做代码评审。
---

# 发布到 Vercel 生产环境

## 输入

从用户消息中提取：

- 分支名（必填，能从上下文判断则不问）
- 版本类型（可选：`patch` / `minor` / `major`）；未给则按变更推导并说明理由
- Vercel 项目名与 team（可选）；未给则通过 MCP 列出候选，多个同名时让用户确认

规则：

- 只做合并与发布；需要改代码时停下，让用户回到实现环节
- 冒烟检查没有通用默认，必须由用户提供或从项目脚本确认
- Vercel MCP 不可用或未授权时停下说明，不要擅自改用 CLI 或猜测结果

## 路径与产物

- 一个需求 = 一个分支 = 一个目录：`feat/user-auth` → `docs/feat-user-auth/`
- 本环节产物：`docs/<branch>/release.md`、`CHANGELOG.md`、版本文件
- 模板：本 skill 目录下的 `references/release-template.md`
- 只写本环节产物，不改业务代码

## 项目命令

内置默认（TypeScript + React + Node，可被项目实际情况覆盖）：

| 用途 | 默认值 |
|---|---|
| 类型检查 | `pnpm tsc --noEmit` |
| 静态检查 | `pnpm eslint .` |
| 测试 | `pnpm vitest run` |
| 版本文件 | `package.json` |
| 合并目标 | `main`（固定，不改用其他分支） |

选择顺序：用户本次给出的命令 → 项目 `package.json` 中的 scripts → 停下来询问。

若项目根存在 `docs/conventions.md`，读取；**不存在则跳过，不要创建**。

## Vercel MCP 的能力边界

连接 Vercel 官方 MCP（`https://mcp.vercel.com`）后，先确认当前连接实际暴露了哪些工具（常见：`list_projects`、`list_deployments`、`get_deployment`、`get_deployment_build_logs`、`get_runtime_logs`、`deploy_to_vercel`），以实际工具名为准。

- **只读为主**：项目、部署列表、构建日志、运行时日志、Analytics 都可以读
- **写操作有限**：`deploy_to_vercel` 是从文件树部署，不保证能对已有项目的任意 commit 触发 production
- **主发布路径**：合并并 push `main` → Vercel Git 集成自动构建 production，MCP 负责定位项目、跟踪部署状态、读日志、确认域名
- 只有当 MCP 明确提供「对已有项目触发 production 部署」的能力、且用户确认时，才用它直接触发
- 任何情况下都不要在部署未真正发生时说“已通过 MCP 发布”

## 前置检查

1. 读 `references/release-template.md`
2. 工作区干净（无未提交改动）；不干净则停止
3. 确认 `main` 分支存在；不存在则停止，不要改用 `main` 或其他分支
4. 评审门禁（两道）：
   - `docs/<branch>/review.md` 存在且 `status: pass`；`blocked` → 停止，列出 open_p0 / open_p1 与未处理条目；不存在 → 询问「先做评审」还是「明确 waive」，waive 必须写原因并记入发布记录
   - `review.md` 的 `head_sha` 与当前 `git rev-parse HEAD` 一致；不一致说明评审后又改过代码 → 停止，要求重新评审
   - **高风险变更（鉴权 / 支付 / 数据迁移）不允许 waive**
5. `tasks.md` 中本分支任务均为 `done`，或有明确的延后说明
6. 用 MCP 确认目标项目：`list_projects` / `get_project` 定位，确认 team 与项目；多个候选或无权访问 → 停止，让用户确认或完成授权
7. 让用户确认冒烟检查项，以及当前 production 的部署（用于回滚）：记录其 deployment id 与 URL

## 步骤

1. **汇总变更**：按 Added / Changed / Fixed / Removed 列出，来源是 commit 与任务清单
2. **定版本号**：patch（修复）/ minor（向后兼容新增）/ major（不兼容），给出理由
3. **更新版本文件与 CHANGELOG**，提交到功能分支
4. **本地门禁**：类型检查 → lint → 测试；任一失败则停止，不合并、不部署
5. **记录合并前状态**：`PRE_MERGE_SHA=$(git rev-parse main)`，记下当前 production 的 deployment id / URL
6. **合并到 main**：
   - `git checkout main` → `git pull --ff-only`
   - `git merge --no-ff <branch>`
   - 冲突 → 停止并报告冲突文件，不要自动解决，不要强推
7. **合并后重跑测试**：失败 → 停止，不 push、不部署，报告需要如何处理本地合并结果
8. **推送**：`git push origin main`（普通 push，禁止 `--force`）；记录 `MERGE_SHA`
9. **触发 production 部署**，按能力二选一，并在发布记录写明用了哪种：
   - MCP 具备 production 部署能力 → 调用并记录 deployment id / URL
   - 否则依赖 Git 集成 → 用 `list_deployments` 找到 `MERGE_SHA` 对应的 production 部署；等待期内没有出现新部署 → 停止，检查 Git 集成是否已连接，不要自行修改项目配置
10. **等待构建**：`get_deployment` 轮询状态；失败 → `get_deployment_build_logs` 定位失败步骤，报告并停止
11. **冒烟**：对 production 域名执行用户确认的冒烟项；失败 → 按回滚方案处理
12. **发布后观察**：约 15 分钟内看错误率、延迟与核心流程（`get_runtime_logs` / Analytics）；达到回滚阈值就回滚
13. **回滚**（需要时）：
    - 优先用 Vercel 的 Instant Rollback / promote，把 production 指回步骤 5 记录的 deployment
    - 若 MCP 不支持该操作，给出控制台路径并等用户执行；代码层面可 `git revert` 合并提交后 push，但必须先经用户确认
14. **写发布记录** `docs/<branch>/release.md`：版本、PRE_MERGE_SHA、MERGE_SHA、部署 id / URL、触发方式、构建与冒烟结果、观察结果、回滚目标与步骤
15. **分支收尾**：默认保留功能分支；用户明确要求删除时才删，删除前确认已合并且已推送
16. **沉淀经验**：把本次踩坑整理给用户，由用户决定是否写入 `docs/conventions.md`

## 边界

- 不改业务代码；需要改则停下，由用户回到实现环节
- 不跳过评审门禁、冒烟与发布后观察
- 不 force push、不重写 `main` 历史、不删除已发布的 tag 或部署
- 不在发布过程中顺手重构
- 不用 CLI 或控制台操作替代 MCP 而不告知用户

## 停止条件

- 工作区有未提交改动、或目标分支不是 `main` 且 `main` 不存在
- 评审未通过，或评审后又改过代码（`head_sha` 不一致）
- 合并冲突
- 本地门禁或合并后测试失败
- Vercel MCP 未授权、项目不明确、或部署迟迟未出现
- 构建失败、冒烟失败、发布后异常达到回滚阈值
- 版本号或 tag 已存在 → 确认是新版本还是重发

## 输出

- `docs/<branch>/release.md`
- `CHANGELOG.md` 与版本文件更新
- `main` 合并结果：PRE_MERGE_SHA → MERGE_SHA
- 生产部署：deployment id、production URL、构建结论
- 一句话摘要：版本、是否上线成功、回滚入口
