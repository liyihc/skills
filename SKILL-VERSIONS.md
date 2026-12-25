# 全局技能版本台账

> 由 `global-skill-version` 技能维护。
> 结构：上面是「技能 → 来源」索引；下面是「来源列表」，每个来源的版本与**更新方式**写在那里（各来源不同）。
> 手写内容放在文末「备注」，更新台账时原样保留。

**最近核对:** 2026-11-18
**扫描范围:** `~/.agents/skills`（仅此目录）

## 技能 → 来源

| 技能 | 来源 |
| --- | --- |
| ask-matt | mattpocock/skills |
| code-review | mattpocock/skills |
| codebase-design | mattpocock/skills |
| diagnosing-bugs | mattpocock/skills |
| domain-modeling | mattpocock/skills |
| grill-with-docs | mattpocock/skills |
| implement | mattpocock/skills |
| implement-spec | mattpocock/skills |
| improve-codebase-architecture | mattpocock/skills |
| pr | mattpocock/skills |
| prototype | mattpocock/skills |
| research | mattpocock/skills |
| retro | mattpocock/skills |
| setup-matt-pocock-skills | mattpocock/skills |
| tdd | mattpocock/skills |
| to-spec | mattpocock/skills |
| to-tickets | mattpocock/skills |
| triage | mattpocock/skills |
| wayfinder | mattpocock/skills |
| wizard | mattpocock/skills |
| grill-me | mattpocock/skills |
| grilling | mattpocock/skills |
| handoff | mattpocock/skills |
| teach | mattpocock/skills |
| to-questionnaire | mattpocock/skills |
| wait-what | mattpocock/skills |
| writing-for-agents | mattpocock/skills |
| herdr | herdrdev/herdr |
| serial-implement | 本地自建 |

## 来源列表

| 来源 | 版本 | 更新方式 | 上次核对 | 备注 |
| --- | --- | --- | --- | --- |
| github.com/mattpocock/skills | 1.3.2（tag `v1.3.2`） | 先按「偏好」对比并合并本地改动；git 从 GitHub 拉取，checkout 目标 tag（当前 `v1.3.2`），把正式技能合并写入 `~/.agents/skills/`（**不用 npx**），不包含in-progress、deprecated等。且在技能废弃时，需要将其删除并告知用户 | 2026-10-29 | 已核实与 v1.3.2 一致（仅 CRLF 换行差异）；`to-tickets` 保留本地 `slice-sizing` 与 granularity 改动，已合并进新版。`grilling` 有本地改动（2026-12-10）：改为先查完再问，同步上游时须合并保留。`grill-me` 在 v1.3.2 仅新增 `agents/openai.yaml`（未拷）。由 AI 手动安装。上游技能位于 `skills/<桶>/<技能>/`；本组只取 engineering 20 + productivity 7，**未取** `misc` 4 个、`in-progress` 7 个与 `deprecated`。 |
| github.com/herdrdev/herdr | 未核实 | herdr安装或更新时，自动更新 | 2026-10-05 | 独立来源，单独维护。 |
| 本地自建（非上游） | — | 直接编辑 `~/.agents/skills/<技能>/SKILL.md`，更新后台账加一行 | 2026-12-26 | 用户自建技能，非 mattpocock/skills 上游：`serial-implement`。 |

## 偏好

- 技能安装/更新**不使用 `npx` / `skills` CLI**：用 git 从 GitHub 拉取后手动拷贝。
- **更新外部来源技能时**：先对比本地副本与该来源在台账记录的版本，列出本地自有改动，再合并进新版，**不得直接覆盖**；合并**必须有人参与确认**，动手前要说明合并策略、改动范围与内容。
- 台账在技能更新时更新。

## 版本历史

| 日期 | 来源 | 从 | 到 | 说明 |
| --- | --- | --- | --- | --- |
| 2026-10-05 | mattpocock/skills | — | 1.3.1 | 首次记录（已核实） |
| 2026-10-07 | 本地自建 | — | — | 新增 `serial-implement` |
| 2026-10-22 | 本地自建 | — | — | `serial-implement` 改为以 spec 为唯一口径，开工前核对 ticket 重心并排除无依据约束 |
| 2026-10-22 | 本地自建 | — | — | `serial-implement` 探索问题一次问全、笔记带逐 ticket 落点清单并随派发传递；implementer 成批发出互不依赖的读/改 |
| 2026-10-22 | 本地自建 | — | — | `serial-implement` 简化：口径收拢到第 1 步、开工核对改为派发前自检、审查与修复合并为一节、run 目录按各仓约定（不进版本库即可） |
| 2026-10-27 | 本地自建 | — | — | `serial-implement` 增加前置探索简报与落点维护 |
| 2026-10-27 | 本地自建 | — | — | `serial-implement` 简化：简报作为唯一落点来源，去掉 run 目录与重复的落点传递 |
| 2026-10-27 | 本地自建 | — | — | `serial-implement` 探索改为单 agent；收敛暂停点与简报目录规则 |
| 2026-10-29 | mattpocock/skills | 1.3.1 | 1.3.2 | 按合并规则同步 27 个技能；19 个上游文件更新，`to-tickets` 的 `slice-sizing` 与 granularity 本地改动已合并保留 |
| 2026-11-18 | 本地自建 | — | — | `serial-implement` 增加子智能体复用（上下文 < 20% 窗口且对本票有帮助）与 `scripts/context_usage.py` 上下文查询；implementer 不再 reset/压缩提交，改为完成后提交，收尾由主 agent 把 review 修复压成一个 `fix:` 提交再 `merge --no-ff` |
| 2026-11-19 | 本地自建 | — | — | `serial-implement` 修正上下文窗口来源：`/api/model` → sqlite `kv` 目录缓存 → 旧 `models.json` 三级回退，记录新增 `limit_source`，`no-limit` 改名 `limit-unknown`；`--candidates` 只做机械筛，合格阈值（`percent` < 20，或窗口未知时 `context` ≤ 150000）只写在 SKILL.md；删除复用处「超过窗口 70% 停下报告」；新增 `scripts/test_context_usage.py` 回退链自检 |
| 2026-12-10 | mattpocock/skills | 1.3.2 | 1.3.2 + 本地改动 | `grilling` 改为先查完再问；下次同步上游须合并保留 |
| 2026-12-18 | 本地自建 | — | — | `serial-implement` 提交信息改用仓库正常格式，不再加 `01`、`02` 等 ticket 编号前缀或正文编号；简报共享约定补充提交信息约定 |
| 2026-12-18 | 本地自建 | — | — | `serial-implement` 去掉 `tdd` 调用，改为按需写测试（测试如注释，按意图/边界/回归风险决定，不强制每票或行为改动必测）；新建测试设施/依赖或范围超出验收标准须先与用户商量；报告带固定测试行并运行相关测试；review 不自动按缺失测试开 finding |
| 2026-12-26 | 本地自建 | — | — | `serial-implement` 增加「验证只覆盖本票改动、不重复全量验收」：只跑受影响测试/检查，不重跑全量测试或整包构建；多设备只验改动点，完整验收留到收尾统一一次；复用缓存/工具链、长命令设超时或转后台；踩坑与验证事实必须写进简报「更正」；主 agent 派发时带上验证范围与已知坑，ticket/spec 验收条款与用户新指示冲突时以用户为准 |
| 2026-12-26 | 本地自建 | — | — | `serial-implement` 修正同日口径：自动化测试每票可跑全量（不限制为受影响测试），仅真机/设备只验改动行为、不做每票全量真机验收；重构精简 SKILL.md（约 14.7KB → 9.3KB），抽离 `references/brief-template.md`（简报模板/铁律/骨架）与 `references/implementer-guide.md`（验证范围/开工约定/完工报告） |

## 备注

<!-- 手写内容，更新台账时原样保留 -->
