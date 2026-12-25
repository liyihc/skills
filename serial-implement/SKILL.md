---
name: serial-implement
description: 串行实现一批 ticket，逐条按 spec 核对口径；全部完成后统一 code-review、按预算修复，再把逐 ticket 提交合回主分支。
disable-model-invocation: true
---

# Serial Implement

把一批 ticket **串行**实现到一条 integration branch：派发前按 spec 核口径、排除无依据约束；全部完成后**统一审查一次**、按预算修复；最后把逐 ticket 提交与修复提交本地 `--no-ff` 合回主分支（保留集成分支）。ticket 形式同 `to-tickets`（要构建什么 / blocked by / 验收标准）；缺 ticket 让用户先跑 `/to-tickets`。

- **口径**：spec 是唯一依据；ticket 只在 spec 覆盖范围内有效，冲突以 spec 为准。
- **简报**：开工前按需探索，按 `<本技能目录>/references/brief-template.md` 产出；后续 implementer 只认简报。
- **验证**：自动化测试可跑全量；真机只验本票改动，完整验收留到收尾一次；不从头重建，复用缓存/产物。
- **踩坑**：必须写进简报「更正」传给后续票。

## 1. 读 ticket、任务图与 spec

- 列全部 ticket 与 blocked-by；blocker 未完成不开工，按 blockers-first 一次一个。
- 定位 **spec 工件**：ticket 引用的 issue、用户给的路径，或 `docs/`、`specs/`、`.scratch/` 下匹配文件。没有 → 开跑前问用户一次：补 spec，或接受退化口径「以 ticket 为唯一口径，本轮不做来源核查」。
- 不在这里审计验收项；来源核对统一在第 4 步派发前。

**完成**：清单含 blocked-by、顺序合规；spec 指针确定或已选退化口径。

## 2. 探索与简报

简报按 `<本技能目录>/references/brief-template.md`（含模板与铁律）写；implementer 是全新上下文，简报是唯一交付物（探索只是填充方式）。复用子智能体省的是读文件，简报与排除清单仍整份重发。

- 能说出每票落点（相关文件/入口、现有测试、构建-测试命令、模块约定），且依据是本 session 读过/讨论过的事实（含 `/to-tickets`）→ 主 agent 直接写。
- 否则派一个**可写文件的 general 子智能体**：给全部 ticket、spec 指针、`<本技能目录>/references/brief-template.md` 绝对路径与预算，写进简报后只回「简报绝对路径 + 各票落点数/无落点项 + 未决问题 + ≤10 行摘要」。派发直接给模板与预算，不加更长的「必须覆盖」清单。拿不准就探索。
- **范围/预算**：ticket 区域并集 + 共享约定，够开工即可；先读 `GLOSSARY.md` 与相关 ADR（`docs/agents/domain.md`）。每票落点 ≤6 条（到「文件 + 符号」）；整轮约 40 次读、20 次搜索/命令封顶，简报 ≤8 KB；到预算就写，没探到的记未决问题。
- **路径**：选不进版本库、后续子智能体可读的位置；优先仓库忽略临时区，否则 `$TMPDIR` → `/tmp` → `%TEMP%` 下建 `serial-implement-<feature-slug>-<timestamp>/`（slug 沿用 spec/tickets）。目录放 `brief.md` 与逐票口径核对记录；派发任何 implementer 前定好绝对路径。

**完成**：简报在既定绝对路径，按模板各节填好或 N/A；每票有落点（自写核对/探索看摘要）；未决问题已列；影响落点或可信度的冲突暂停问用户；跳过探索在开头写依据；无落点 → 补探或问用户。

## 3. 建 integration branch

从主分支切 `feature/<slug>`，全程在此分支工作。

## 4. 串行实现

> **派发前闸门（每票必过）**：跑 `uv run python <本技能目录>/scripts/context_usage.py --candidates`（默认取 `OPENCODE_SESSION_ID`；非 Windows 用 `python3`）。合格候选 = `why` 为空且 `percent` < 20，或 `why` 为 `limit-unknown` 且 `context` ≤ 150000，且你判断「现有上下文对本票有帮助」。无合格候选（含脚本非 0/环境不支持）或判断不复用 → 完成报告写明原因。**未做视为该票未完成。**

每票派发一个 implementer——新开子智能体，或复用本轮已完成子智能体（见下）——直接写 integration branch（不开 worktree/分支、不 merge）。派发消息给：本 ticket、spec 相关段落与指针、**简报绝对路径**（本票落点读对应节；缺了先补）、累积「已排除，不要实现」清单、**验证范围**、**`<本技能目录>/references/implementer-guide.md` 绝对路径**（开工约定与完工报告格式在其中；也可把要点贴进消息）。

**复用判断**：机械筛（运行中/无 token 记录/只读 agent）与字段（`context`/`limit`/`limit_source`/`percent`/`why`）由脚本给，闸门只认上条线。线内只看**能否省文件读取**：本票落点多数文件在该会话读过/改过 → 复用；多数落在它没碰过的仓库/模块（尤其跨仓库）→ 新开。同一张票的修复/补丁例外：必须回打原会话（第 5 步）。复用派发须写明：这是新 ticket、验收以本条为准、上票结论仅参考、整份排除清单、`agent` 与原会话相同（否则调用失败）。

**派发前核口径（父会话）**：逐条给验收项标 spec 来源——有依据照做；无依据排除并记入「已排除」；两种解释都成立才算**不确定**，暂停整条串行、一次列给用户并附推荐答案。实现细节（命名/复用哪个 helper/文件放哪）由 implementer 定；不改行为的纯技术改动可以 ticket 为口径，报告标「无 spec 依据」。

**验证范围**：派发前定并随消息传给 implementer；口径见 `<本技能目录>/references/implementer-guide.md`。概要：自动化测试可跑全量；真机/设备只验本票改动行为，不做每票全量真机验收/冒烟；完整验收（完整 E2E/全流程）留到全部 ticket 完成后收尾统一一次，或按用户指定节点；不从头重建，复用产物/缓存/daemon 与工具链路径；长命令设合理超时或转后台，卡住查日志/换法。

**implementer 开工约定与完工报告**：见 `<本技能目录>/references/implementer-guide.md`。

一次只跑一票，完成才开下一票；本票排除项并入累积清单传给后续 implementer。主 agent 每票报告附固定行 `复用决策：复用 <sessionID>（占用 X%）/ 新开（原因）`，与 implementer 的「简报已更新」一并落档；信任报告，不逐条复核。派发下一票前带上验证范围与简报里的已知坑/缓存/工具链事实；ticket/spec 强制验收条款与用户新指示冲突时以用户确认的为准，不确定先问。

**完成**：验收项派发前核过口径；排除项未实现；每票已提交、消息合规无票号、只含本票文件；报告含测试行与结果；简报按需更新并声明；复用决策已写。

## 5. 审查与修复（最多 2 轮）

全部完成后，调 Skill 工具用 `code-review`：固定点 = integration branch 起点（主分支），spec 源 = 第 1 步的 spec 工件；ticket 只作上下文，不进 Spec 轴。退化口径下 spec 源 = ticket 列表，报告注明来源核查已禁用。**简报不交给 code-review**（Spec 轴直接读 spec，Standards 轴直接读仓库标准文件，避免二手摘要成第二事实源）。

只修两类 finding：**严重/非常严重**（spec 要求缺失或实现错误（正确性），或文档化标准被违反且影响行为）；**改动量小**（约一次重命名/几行，低风险）。其余跳过：纯判断类 baseline 坏味道、风格偏好、推测性泛化、重构代价大而无行为收益。缺失测试只在 spec 或仓库标准明确要求测试时按规格/标准问题处理，否则最多备注给用户，不自动修。修前按第 1 步口径核对：finding 必须能追溯到 spec，spec 从未写明就停下列给用户，不直接修。

修复由 implementer 子智能体做，优先复用该 finding 所属 ticket 的 implementer；修不动就新开一个（带 ticket + 剩余 finding + 分支指针）。修复提交留在 integration branch，第 6 步压成一个 `fix:` 提交。

**复核与预算**：全局最多 2 轮（一轮修复 + 一轮复核）。复核只验上轮 finding；新发现仅限 hard violation 或正确性 bug，判断类记录给用户，不再开新 finding。预算用尽或同一问题追不动 → 停下列给用户，不扩轮、不扩范围；剩余项用用户语言重新编号交用户决定。

**完成**：review 无保留项；或 2 轮预算用尽且剩余项已列给用户。

## 6. 本地收尾

合并前把 review 修复提交全部压成一个，消息 `fix: code-review 修复（N 项）`；无修复则跳过。只压修复段，逐 ticket 提交不动。

切回主分支 `git merge --no-ff <integration-branch>`，保留集成分支；冲突或异常停下交用户，不在合并过程中顺手改代码。

**完成**：主分支历史为「逐 ticket commit → `fix: code-review 修复（N 项）`（若有）→ merge commit」；报告 merge commit、逐 ticket commit 列表、改动摘要，以及排除项汇总、spec 冲突记录、标为「无 spec 依据」的 ticket。不 push、不开 PR。
