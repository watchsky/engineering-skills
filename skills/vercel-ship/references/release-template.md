---
status: draft
version: 1
updated: <YYYY-MM-DD>
branch: <feat-slug>
upstream: docs/<feat-slug>/review.md
upstream_version: 1
---

# <特性名称> 发布记录（Vercel）

## 1. 版本信息

- 版本号：
- 发布日期：
- 分支：
- 合并目标：`master`
- 发布方式：Vercel production
- Vercel 项目 / team：
- 评审结论：<pass / waived（原因）>

## 2. 变更摘要

**Added**
- 

**Changed**
- 

**Fixed**
- 

## 3. 发布前检查

- [ ] 全部任务为 `done`，或有明确延后说明
- [ ] 类型检查 / lint / 测试全绿
- [ ] 评审 `status: pass`，且 `head_sha` 与当前 HEAD 一致
- [ ] Vercel 项目与 team 已确认，MCP 已授权
- [ ] 冒烟检查项已确认
- [ ] 回滚目标部署已记录（deployment id / URL）
- [ ] 数据库迁移已测试、可回滚、已备份（如适用）
- [ ] 功能开关默认值与回滚状态已确认（如适用）
- [ ] 不兼容接口已通知消费方并写明过渡期（如适用）

## 4. 部署信息

| 项目 | 值 |
|---|---|
| PRE_MERGE_SHA（master） |  |
| MERGE_SHA（合并提交） |  |
| 触发方式 | Vercel MCP / Git 集成 |
| Deployment ID |  |
| Production URL |  |
| 构建结论 |  |
| 构建耗时 |  |

## 5. 冒烟结果

| 检查项 | 结果 | 备注 |
|---|---|---|
|  |  |  |

## 6. 发布后观察

| 观察项 | 基线 | 实际 | 结论 |
|---|---|---|---|
| 错误率 |  |  |  |
| P95 延迟 |  |  |  |
| 核心用户流程 |  |  |  |

- 观察时长：<建议至少 15 分钟，或按项目实际>

## 7. 回滚方案

- 触发条件：<错误率超过 __%、P95 延迟超过 __ms、核心流程失败的具体表现>
- 回滚目标：<上一个 production 的 deployment id / URL>
- 回滚步骤：<Instant Rollback / promote 的具体操作；必要时 revert 合并提交>
- 数据一致性：<回滚后数据如何处理>

## 8. 发布后确认

- [ ] 生产域名可用，关键用户流程正常
- [ ] 错误率与延迟在基线内
- [ ] CHANGELOG 与版本号一致
- [ ] `master` 已推送，功能分支状态已说明
- [ ] 经验已整理，用户决定是否写入 `docs/conventions.md`
