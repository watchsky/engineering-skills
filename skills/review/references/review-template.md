---
status: blocked              # pass | blocked
version: 1
updated: <YYYY-MM-DD>
branch: <feat-slug>
base: <main 或上一个 tag>
base_sha: <BASE_SHA>
head_sha: <HEAD_SHA>
round: 1
open_p0: 0
open_p1: 0
upstream: docs/<feat-slug>/tasks.md
upstream_version: 1
---

# <特性名称> 代码评审

## 1. 评审范围

- 变更：<文件数、主要模块>
- 基线：<base>
- BASE_SHA → HEAD_SHA：`<sha>` → `<sha>`
- 对照依据：`docs/<branch>/prd.md`、`docs/<branch>/ui-design.md`、`docs/<branch>/tech-design.md`、`docs/<branch>/tasks.md`、`docs/conventions.md`
- 已通过的门禁：<类型检查 / lint / 测试>

## 2. 结论

- status: pass | blocked
- open_p0: <n>、open_p1: <n>（`open` = 状态为 `pending` 或 `wontfix` 的 P0 / P1）
- 非阻塞项：P2 <n>、P3 <n>
- 若需产品 / 方案决策：标 `blocked`，并在对应问题注明「需讨论」

## 3. 问题清单

> ID 一旦分配不再改变，后续轮次继续编号。状态只允许 pending / fixed / wontfix / invalid。

| ID | 级别 | 文件:行 | 问题 | 为什么是问题 | 期望修复 | 验收方式 | 状态 |
|---|---|---|---|---|---|---|---|
| R-01 | P0 | src/auth/session.ts:42 | 会话 token 未校验过期 | 过期 token 仍可访问受保护接口 | 校验过期时间并返回 401 | 新增用例：过期 token 被拒 | pending |

> 只写“建议优化”不算一条发现，必须说明影响、期望修复与验收方式。

## 4. 需求覆盖核对

| 需求 / 任务 | 是否实现 | 证据 |
|---|---|---|
| FR-1 |  |  |

## 5. 做得好的地方

- <正向观察，便于后续沿用>

## 6. 建议沉淀的规则

> 项目维护 `docs/conventions.md` 时才写入，否则只在报告中列出。

- [ ] <反复出现的问题>

## 7. 处理记录

| 日期 | 执行方 | 条目 | 结果 | 说明 |
|---|---|---|---|---|
|  | review | — | round 1: blocked | open P0 1 / P1 0 |
|  | fix | R-01 | fixed | 增加过期校验与用例，见 session.test.ts |

## 8. 下一轮放行条件

- [ ] 所有 P0、P1 状态为 fixed / invalid，或 wontfix 已获用户确认
- [ ] 门禁全绿
- [ ] 新一轮评审记录的 `head_sha` 与发布时的 HEAD 一致
