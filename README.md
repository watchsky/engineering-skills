# Engineering Skills

一套面向 AI 编码代理（Claude Code、Trae 等支持 Agent Skills 的宿主）的软件工程全流程技能集。

每个技能负责研发流程中的一个环节，输入上一环节的文档、输出本环节的产物，互不越界。组合起来即可把一句需求推进到「可评审、可发布」。

## 工作流

```
prd ──▶ ui-design ──▶ tech-design ──▶ tasks ──▶ build-task ──▶ review ──▶ fix-review ──▶ ship / vercel-ship
 需求        界面          技术方案        拆解        实现           评审          修复评审           发布
```

- `ui-design` 仅在需求涉及界面时需要，且先于 `tech-design` 完成（否则技术方案的 UI 落点为 `TBD`）。
- `fix-review` 只在评审存在阻塞项时进入，修复完需重新执行 `review`（轮次 +1，最多 2 轮）。
- `ship` 为通用发布；`vercel-ship` 是面向 Vercel 生产环境的专门发布流程（合并 `main` + 触发 production 部署 + 验证）。

## 技能清单

| 技能 | 何时使用 | 产物 |
|---|---|---|
| [prd](skills/prd/SKILL.md) | 写需求、规划功能、梳理范围与验收标准 | `docs/<branch>/prd.md` |
| [ui-design](skills/ui-design/SKILL.md) | 定 UI 规范、设计系统、界面视觉与交互说明 | `docs/ui-spec.md`、`docs/<branch>/ui-design.md`、`docs/<branch>/ui-preview.html` |
| [tech-design](skills/tech-design/SKILL.md) | 技术方案、架构设计、技术选型、RFC | `docs/<branch>/tech-design.md` |
| [tasks](skills/tasks/SKILL.md) | 拆任务、开发计划、排期 | `docs/<branch>/tasks.md` |
| [build-task](skills/build-task/SKILL.md) | 实现某个任务（TDD、跑门禁） | 代码、测试、`tasks.md` 状态更新、截图 |
| [review](skills/review/SKILL.md) | 上线前代码评审、判断能否发版 | `docs/<branch>/review.md` |
| [fix-review](skills/fix-review/SKILL.md) | 按评审报告修复问题 | 代码、测试、`review.md` 状态更新 |
| [ship](skills/ship/SKILL.md) | 通用发版、上线、打包发布 | `docs/<branch>/release.md`、`CHANGELOG.md`、版本文件 |
| [vercel-ship](skills/vercel-ship/SKILL.md) | 发布到 Vercel 生产环境 | 同上 + Vercel deployment 记录 |

## 目录结构

```
skills/
├── prd/            SKILL.md + references/prd-template.md
├── ui-design/      SKILL.md + references/(ui-spec、ui-design、ui-preview 模板)
├── tech-design/    SKILL.md + references/tech-design-template.md
├── tasks/          SKILL.md + references/tasks-template.md
├── build-task/     SKILL.md
├── review/         SKILL.md + references/review-template.md
├── fix-review/     SKILL.md
├── ship/           SKILL.md + references/release-template.md
└── vercel-ship/    SKILL.md + references/release-template.md
```

每个技能目录下的 `SKILL.md` 包含 `name` 与 `description` frontmatter，宿主依据 `description` 判断何时触发；`references/` 中存放该环节使用的文档模板。

## 文档约定

**一个需求 = 一个分支 = 一个目录。** 分支 `feat/user-auth` 对应目录 `docs/feat-user-auth/`（`/` 换成 `-`，不加序号前缀）。

```
docs/
├── ui-spec.md                 # 跨需求共享的 UI 通用规范（固定位置）
├── conventions.md             # 项目工程约定（可选，存在即作为评审/实现/发布的附加约束）
└── feat-user-auth/
    ├── prd.md
    ├── ui-design.md
    ├── ui-preview.html        # 单文件静态预览，双击可开
    ├── tech-design.md
    ├── tasks.md               # 同时充当进度账本
    ├── review.md
    ├── release.md
    └── screenshots/           # page / flow 级界面验证截图
```

文档均带 frontmatter，核心字段：

- `status`：`draft` → 用户确认后 `approved`；评审为 `pass` / `blocked`
- `version`、`updated`、`branch`、`upstream`、`upstream_version`：用于串联上下游版本
- `review.md` 额外记录 `base_sha` / `head_sha` / `round` / `open_p0` / `open_p1`，发布前会校验 `head_sha` 与当前 HEAD 一致

## 贯穿全流程的规则

- **测试先行**：`build-task` 强制 TDD——没先失败的测试就不写生产代码，并以 `tasks.md` 作为跨会话的进度账本。
- **门禁**：默认 `tsc --noEmit` → `eslint` → `vitest run`，可被项目 `package.json` scripts 覆盖；判断不了就停下来问，不猜。
- **界面验证分层**：任务标注 `ui: component / page / flow`，`page` 与 `flow` 必须在真实浏览器中操作并截屏留证。
- **评审只认证据**：只依据 diff 与 `docs/` 中的文档，不看实现过程的辩解；P0 / P1 阻塞发布。
- **发布前置**：工作区干净、评审 `pass`、`head_sha` 一致、任务 `done`；高风险变更（鉴权 / 支付 / 数据迁移）不允许 waive 评审。
- **边界清晰**：每个技能只写自己的产物，不越界改其他文档或业务代码。

## 使用方式

1. 将 `skills/` 下各技能目录放到宿主的技能目录中（例如 Claude Code 的 `.claude/skills/`，或项目的 `.trae/skills/`）。
2. 在对话中直接描述意图，宿主会按 `description` 匹配技能，例如：
   - 「帮我写个用户登录的 PRD」
   - 「给这个需求做技术方案」
   - 「把 tasks.md 里剩下的任务都做完」
   - 「上线前评审一下这次改动」
   - 「部署到 Vercel 生产」
3. 按上面的工作流顺序逐个环节推进；每个环节的文档 `status` 变为 `approved` 后再进入下一环。

## 推荐节奏

| 阶段 | 技能 | 结束标志 |
|---|---|---|
| 想清楚要做什么 | `prd` | `prd.md` approved |
| （涉及界面）想清楚长什么样 | `ui-design` | `ui-design.md` approved，预览可看 |
| 想清楚怎么做 | `tech-design` | `tech-design.md` approved |
| 拆成可执行单元 | `tasks` | `tasks.md` approved，依赖无环 |
| 实现 | `build-task` | 任务逐个 `done`，门禁全绿 |
| 把关 | `review`（+ `fix-review`） | `review.md` pass，无 open P0/P1 |
| 上线 | `ship` / `vercel-ship` | `release.md` 记录完整，发布后观察通过 |
