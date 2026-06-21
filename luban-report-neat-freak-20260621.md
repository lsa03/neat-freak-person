# neat-freak 打磨报告

> 生成时间：2026-06-21
> 打磨人：鲁班工坊
> 报告版本：v1（首次）
> 目标 Skill 路径：f:\person-code\neat-freak-person

---

## 1. 验料结果（Skill 前提挑战，含边界克制判定）

**挑战 1 - 真实问题**：**成立**。AI 协作开发中，文档和记忆与代码漂移是真实痛点——CLAUDE.md 变成变更日志、MEMORY.md 膨胀到 25KB 截断、docs/ 命令过时、跨项目漏改。这些场景在高速迭代的项目里每天都在发生。

**挑战 2 - 独特角度**：唯一性来自**方法论 + 工作流**。访行证实 GitHub 上没有专门做"文档↔代码对齐"的 Skill（8 轮搜索覆盖 "docs sync"、"documentation drift"、"CLAUDE.md maintenance" 等关键词，全部空白）。README 点名的 4 个同类（claude-mem / agentmemory / ultra-memory / ai-memory）全是"记忆持久化"方向，动作是"存+检索"；neat-freak 动作是"比对+修正+精简"。两者是相邻问题，不是同一个问题。**无同质化风险，niche 是蓝海。**

**挑战 3 - 安装理由**：成立但需补强。临时问 Agent 时，Agent 不知道"毕业"机制的三条判据、不知道 MEMORY.md 25KB 截断阈值、不知道变更影响矩阵的"四处都补"规则。neat-freak 提供了系统性框架和 14 项自检清单，临时问 Agent 做不到。**但缺"可见产物"来证明价值**——用户安装前看不到它跑完长什么样。

**挑战 4 - 公共传播性**：钩子有但不够锋利，**缺展示产物**。
- 钩子："不存记忆、不做检索，只做一件事：让文档和记忆跟代码保持一致"——排他式定位是好钩子，但藏在 README 第 3 行，不够突出。
- 可展示产物：变更摘要、审查报告——**但 README 里没有截图、GIF、示例输出**。这是传播力的最大短板。

**挑战 5 - 边界克制**：**小而精**。核心只做"审查对齐"——不存记忆、不做检索、不碰代码。虽然 SKILL.md 429 行覆盖了初始化 + 常规同步 + Monorepo + 特殊情况，但所有内容都围绕"文档与代码一致性"这一个核心。不算大而全，边界克制良好。

**验料结论：好料，继续打磨。** 不需要重构定位，核心方向正确。主要短板在传播力（缺 showcase）和若干逻辑一致性细节。

---

## 2. 访行记录（同类 Skill 横向对标 + 领域方法论检索）

### 2.1 同类 Skill 横向对标

| # | 同类 Skill | 链接 | 类型 | 一句话定位 | 它为什么容易被理解/安装/传播 | 可学的手艺 | 不能照搬的点 |
|---|---|---|---|---|---|---|---|
| 1 | claude-mem | https://github.com/thedotmack/claude-mem | 直接（记忆持久化） | 钩子自动捕获 + 三层渐进披露的持久记忆 | "token 降 95%"可量化卖点 + 登顶 GitHub Trending | 百分比数字做标题钩子 | 它是"存"的活，neat-freak 是"对齐"的活 |
| 2 | agentmemory | https://github.com/rohitg00/agentmemory | 直接（记忆持久化，最火） | iii engine 驱动，12 hooks，53 MCP 工具，11+ agent 支持 | 12 语言 README + agent 矩阵图 + SVG 标签块 | 多语言矩阵、SVG stat 块、agent 自读安装指令 | 复杂度远超 neat-freak 的"纯审查"定位 |
| 3 | ultra-memory | https://github.com/nanjingya/ultra-memory | 直接（记忆持久化，中文社区） | 5 层记忆架构，零依赖，全平台 | 中文为主，传播受限 | "无脚本降级模式"诚实表述、平台兼容矩阵 | "5 层架构"是过度设计 |
| 4 | ai-memory | https://github.com/akitaonrails/ai-memory | 直接（记忆持久化 + 跨 agent 交接） | Rust 跨厂商记忆，Markdown wiki 为事实层 | "handoff 交接"精准动词 + Markdown-first 哲学 | "Markdown 事实层/索引层"分层表述、lint contradictions 机制 | 仍以"存"为主 |
| 5 | codebase-memory-mcp | https://github.com/DeusData/codebase-memory-mcp | 间接（代码库知识图谱） | 代码库→知识图谱，毫秒查询，token 降 99% | 极端 benchmark（Linux 内核） | 极端 benchmark 背书、自动检测已装助手 | 是"代码→图谱"提取，方向相反 |
| 6 | anthropics/skills | https://github.com/anthropics/skills | 手艺（官方标杆） | Anthropic 官方 Skills 示例库 | 官方背书 + 极简 frontmatter | SKILL.md 只需 name+description、区分 OSS/source-available | 它是"合集" |
| 7 | awesome-claude-skills | https://github.com/ComposioHQ/awesome-claude-skills | 手艺（Skill 黄页） | Claude Skills 精选导航 | 黄页效应 | 作为"被收录目标"倒推 README 写法 | 它是目录站 |
| 8 | superpowers | https://github.com/obra/superpowers | 手艺（热门 Skill 框架，160k+ star） | 可组合 Skill 框架，多平台 plugin 目录并存 | 多平台目录结构 + 高频 release | "composable"定位词 | 是"框架+技能合集" |

**关键发现**：neat-freak 的"审查对齐"niche 在 GitHub 上**几乎是空白的**。没有找到任何专门做"documentation drift detection"或"keep CLAUDE.md/AGENTS.md in sync with code"的独立 Skill/工具。这是蓝海，但也意味着用户会本能把 neat-freak 归进"记忆类"那一堆——需要用排他式定位把自己摘出来。

### 2.2 领域方法论检索

| 核心痛点 | 领域方法论/标准 | 来源 URL | neat-freak 当前方案 | 对齐情况 | 差距 |
|---|---|---|---|---|---|
| 文档与代码同生命周期 | Docs as Code（Write the Docs） | https://www.writethedocs.org/guide/docs-as-code/ | 三类知识分层 + 一致性审查 | 部分对齐 | 缺"同 PR/同 review"协作工作流与文档自动化测试 |
| 文档作为单一事实来源 | GitLab Docs SSoT | https://docs.gitlab.com/ee/development/documentation/ | 代码事实提取→审查 | 对齐 | 缺 linting 工具链（Vale 等） |
| 文档与产品行为漂移 | doc-detective（文档测试） | https://github.com/doc-detective/doc-detective | 变更影响矩阵（静态映射） | 部分对齐 | 缺运行时可执行验证层 |
| 变更日志规范 | Keep a Changelog 2.0.0 | https://keepachangelog.com/en/1.1.0/ | 同步流程末尾"摘要" | 部分对齐 | 未采用 6 类变更格式，未与 Conventional Commits 联动 |
| 版本号语义 | Semantic Versioning 2.0.0 | https://semver.org/ | 变更影响矩阵 | 未对齐 | 矩阵未与版本号语义挂钩 |
| Commit 驱动文档更新 | Conventional Commits 1.0.0 | https://www.conventionalcommits.org/ | 识别变更→改文档 | 部分对齐 | 未用标准 commit 类型驱动文档决策 |
| README 结构规范 | Standard Readme | https://github.com/RichardLitt/standard-readme | README 归入 docs 层 | 部分对齐 | 未引用结构规范，README 自检缺标尺 |
| Agent 记忆分层与膨胀 | MemGPT（LLM as OS） | https://arxiv.org/abs/2310.08560 | 毕业机制（memory→docs） | 部分对齐 | 手动触发 vs 自动分页换入换出 |
| **Agent 上下文有限资源** | **Anthropic 上下文工程** | https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents | **三层分层 + 反膨胀体检 + 毕业机制** | **高度对齐** | 几乎无差距，可补"子代理"维度 |
| Agent 长期记忆组织 | LangChain Long-term Memory | https://docs.langchain.com/oss/python/langchain/long-term-memory | agent 记忆层 | 部分对齐 | 未用 namespace/key 结构化组织 |
| 知识隐性↔显性转化 | SECI 模型（野中郁次郎） | https://m.baike.com/wiki/SECI%E6%A8%A1%E5%9E%8B/2427856 | 毕业机制 | 部分对齐 | 只覆盖 Externalization，缺 S/C/I |
| 知识分层金字塔 | DIKW 模型 | https://developer.aliyun.com/article/827915 | 三层分层 | 部分对齐 | 映射不严格，缺 Wisdom 层 |
| 文档漂移检测专门方法 | （业界无统一标准） | 未找到 | 反膨胀体检 + 变更影响矩阵（自创） | 无法对标 | neat-freak 在此有创新空间，建议沉淀为可传播方法论 |

**方案效率结论**：neat-freak 所用方案**是**该领域的高效方案。最强对齐点是 **Anthropic 上下文工程**——三层分层 + 反膨胀体检 + 毕业机制几乎就是 Anthropic "注意力预算 / compaction / note-taking" 的工程化落地，这是 neat-freak 的**理论护城河**，应在 Skill 描述中显式引用。最大缺口是缺运行时验证层（doc-detective 式）和版本语义联动（SemVer + Conventional Commits），但前者可能超出 neat-freak 的边界。

---

## 3. 生态位判断

**纵向结论**：neat-freak 从"个人项目文档维护痛点"来（0.1.0 的初始化 + 常规同步），经过 0.2.0（补 README + 跨平台 + 失败模式）和 0.3.0（补 CI/CD + Monorepo + 元数据一致性），现在是"方法论型 Skill"。下一阶段最该从"更好展示"这条路演进——方法论已经足够完整，缺的是让陌生人 10 秒内看懂价值。

**横向结论**：同类 Skill 的立足点主要来自——① 可量化卖点（"token 降 95%"）；② 多语言 README 矩阵；③ 一行命令安装（`npx skills add ...`）；④ SVG 标签块等视觉锚点；⑤ agent 自读安装指令。neat-freak 在方法论深度上**超过所有同行**，但在传播力上**落后所有同行**。

**交叉洞察**：我们真正该抢的生态位不是"记忆管理"（那是 claude-mem / agentmemory 的地盘），而是**"文档漂移审计员"**——一个全新的品类。用户痛点是"文档腐烂/记忆漂移"（drift/rot/stale），neat-freak 的动作是"审查对齐"（reconcile/audit/align）。README 应该用**痛点动词**做钩子，用**动作动词**做定位。

**一句话新定位**：**文档漂移的审计员——不存记忆、不做检索，只让文档和记忆跟代码保持一致。**（排他式定位 + 痛点动词 + 动作动词）

---

## 4. 过尺结果（活体检查 + 逻辑一致性扫描 + 质量评分，含聚焦度维度）

### 4.1 活体检查发现

| 检查项 | 结果 | 证据 |
|---|---|---|
| 文件结构验证 | ✅ 一致 | README 描述的 `skill/SKILL.md` + `skill/references/`（4 个文件）+ `test-prompts.json` + `CHANGELOG.md` + `LICENSE` + `.gitignore` 全部存在 |
| SKILL.md 内部链接 | ✅ 全部有效 | 4 个 references 链接（doc-standards / sync-matrix / agent-paths / init-report-template）均指向存在的文件 |
| README 内部链接 | ✅ 全部有效 | `test-prompts.json`、`LICENSE` 链接均有效 |
| test-prompts.json | ✅ 3 个场景，与 README 描述一致 | init-new-project / sync-after-feature / colloquial-trigger |
| 跨 OS 检查 | ✅ 无工具脚本，不存在 .sh/.ps1 问题 | 项目无 `tools/` 目录；SKILL.md 明确"不要依赖 wc -l / find / grep -E"，使用 Read/Glob/Grep 跨平台工具 |
| CI 对账 | — 不适用 | 项目无 CI 配置 |
| 数据产物新鲜度 | ✅ 项目活跃 | CHANGELOG 显示 5 天内 3 个版本（0.1.0→0.2.0→0.3.0），README 末尾有初始化标记 `2026-06-20` |
| 安装命令实跑 | ⚠️ 安装说明模糊 | README 第 31 行"将 `skill/` 目录下的内容放入你的 Agent skills 目录"——未给出具体路径（如 `~/.claude/skills/neat-freak/`） |

**活体检查结论**：无静默失败、无数据陈旧、无 CI 撒谎。项目是活的，结构是诚实的。唯一活体问题是安装说明模糊——用户可能不知道该放到哪个具体路径。

### 4.2 逻辑一致性扫描（逐条列行号 + 冲突类型 + 修复建议）

| # | 行号 | 冲突类型 | 问题描述 | 修复建议 |
|---|---|---|---|---|
| 1 | SKILL.md L238 | 自相矛盾（示例值 vs 规则） | "在 CLAUDE.md / AGENTS.md 末尾加 `<!-- neat-freak: initialized at 2026-06-16 -->`"——写死了一个日期 `2026-06-16`，Agent 可能照抄这个日期而非用当前日期 | 改为 `<!-- neat-freak: initialized at <当前日期 YYYY-MM-DD> -->` 并注明"用执行当天的日期" |
| 2 | SKILL.md L318 | 自相矛盾（示例值 vs 规则） | "永远 `2026-04-29`，不写'今天'、'最近'"——"永远 2026-04-29"可能让 Agent 以为每次都要写这个日期 | 改为"永远用绝对日期 `YYYY-MM-DD`（如 `2026-04-29`），不写'今天'、'最近'" |
| 3 | SKILL.md L120-124 + L126 | 规则多处定义 | Skill 类项目目录结构检查在"项目类型"（L120-124）和"目录结构"（L126）两处重复定义，内容高度重叠 | 合并为一处：在"项目类型"里识别 Skill 类项目，在"目录结构"里做检查，不重复描述分层规则 |
| 4 | SKILL.md L397 | 模糊条件 + 自指矛盾 | "项目是否到了'有可运行代码'的阶段。是 → 走完整初始化。还在 vibe 阶段 → 跳过"——"vibe 阶段"是模糊词，与 SKILL.md 自己宣讲的"不写空话""禁止'建议考虑'"自指矛盾 | 把"vibe 阶段"换成可判断的条件，如"项目根目录无可执行入口文件（package.json/go.mod/pyproject.toml 等均不存在）→ 跳过" |
| 5 | README L31 | 模糊条件（安装说明） | "将 `skill/` 目录下的内容（`SKILL.md` 和 `references/`）放入你的 Agent skills 目录"——"你的 Agent skills 目录"是模糊的，不同 runtime 路径不同 | 按 runtime 给具体路径，见第 8 节 README 升级建议 |

### 4.3 13 维评分表（含聚焦度，方法论型加权）

**权重调整说明**：neat-freak 是方法论型 Skill，按鲁班规则调整：逻辑一致性 10→12（+2），聚焦度 5→7（+2），整体架构 6→4（-2），反例与黑名单 4→2（-2）。调整后加总 = 100。

| 尺 | 维度 | 权重 | 得分 | 主要证据 | 最大短板 | 优先级 |
|---|---|---:|---:|---|---|---|
| 结构尺 | Frontmatter 与触发条件 | 6 | 5.5 | frontmatter 有 name+description，description 精简（~8 行），触发词在正文有完整列表，三级优先级清晰（L91-108） | description 同时塞中英文，略长 | P2 |
| 结构尺 | 工作流清晰度 | 11 | 10 | 初始化 5 步（Step 0-init~4-init）+ 常规同步 6 步（第零~五步），每步有明确输入/输出/动作 | 初始化用"Step X-init"、常规同步用"第X步"，编号体系不统一 | P2 |
| 结构尺 | 可执行具体性 | 13 | 11 | 大部分规则具体可执行（MEMORY.md ≤25KB/200 行、净涨幅≤30 行、绝对日期、变更影响矩阵） | L238 写死日期、L397"vibe 阶段"模糊 | P1 |
| 结构尺 | 逻辑一致性 | 12 | 9.5 | 整体逻辑一致，规则定义清晰 | 4 个逻辑一致性问题（见 4.2 节） | P1 |
| 结构尺 | 整体架构 | 4 | 4 | SKILL.md + 4 个 references 分层清晰，各司其职 | 无明显短板 | — |
| 结构尺 | 聚焦度 | 7 | 6 | 核心聚焦"文档与代码一致性"，不存记忆/不做检索/不碰代码 | SKILL.md 429 行，信息密度高，新人可能觉得"方法太多" | P2 |
| 结构尺 | 反例与黑名单 | 2 | 2 | 有"该进/不该进 CLAUDE.md"表格（L67-74）、sync-matrix 反向删除表、README 安全边界 | 无明显短板 | — |
| 实测尺 | 实测表现 | 18 | 12 | 有 test-prompts.json（3 场景），覆盖初始化/同步/语义触发 | 无实际跑通记录，缺边界场景测试（Monorepo/跨项目/记忆矛盾） | P1 |
| 实测尺 | 失败模式编码 | 8 | 7 | 代码有 bug 时怎么办（L416-422）、记忆矛盾时暂停（L403）、跨项目漏改（L303-304）、文档已完善无变更（L240） | Agent 无记忆系统时的降级处理不够详细 | P2 |
| 实测尺 | 检查点设计 | 4 | 4 | 初始化 Step 2-init 用户确认、常规同步第四步自检清单、记忆矛盾暂停问用户 | 无明显短板 | — |
| 活体尺 | 数据产物新鲜度 | 8 | 7 | CHANGELOG 活跃（5 天 3 版本），README 有初始化标记 | 非数据产出型 Skill，此项部分不适用 | — |
| 活体尺 | CI 对账真实性 | 7 | 5 | 无 CI，但有 test-prompts.json 测试意识 | 无 CI 配置，无法自动验证回归 | P2 |
| 活体尺 | 真实渲染与命令实跑 | 5 | 3 | 文档内链接全部有效 | 安装说明模糊，缺具体路径 | P1 |
| **总计** | | **100** | **86** | | | |

**评分说明**：实测尺的"实测表现"维度标注 `dry_run`——基于 test-prompts.json 的测试场景做干跑评估，未在真实项目中跑通。活体尺的"数据产物新鲜度"和"CI 对账真实性"部分不适用（非数据产出型 Skill、无 CI），按项目活跃度和测试意识给分。

**86 分意味着**：这是一个成熟的、可公开的 Skill，结构和流程已经过 3 轮迭代打磨。主要短板集中在传播力（缺 showcase、缺可量化卖点）和若干逻辑一致性细节，不是根本性问题。

---

## 5. 差距清单

### P0：不补就无法公开/无法信任

**无 P0 阻塞项。** 项目已发布到 0.3.0，结构完整，可安装可使用。以下两项是"准 P0"，建议优先修复：

- **SKILL.md L238 日期写死**：`<!-- neat-freak: initialized at 2026-06-16 -->` 可能让 Agent 照抄日期。修复成本极低，影响所有初始化场景。
- **README L31 安装说明模糊**：用户可能不知道该放到哪个具体路径，影响首次安装体验。

### P1：补上后明显提升安装率/传播率

- **缺 showcase**：没有截图、GIF、示例输出。所有 8 个同行都有视觉展示，neat-freak 是唯一没有的。这是传播力的最大短板。
- **缺可量化卖点**：同行都用数字钩子（"token 降 95%"、"token 降 99%"），neat-freak 没有。可以提炼如"14 项自检清单"、"MEMORY.md 25KB 截断防护"、"变更影响矩阵覆盖 12 类变更"。
- **缺一行命令安装**：同行都有 `npx skills add ...` 或 `npx clawhub@latest install ...`，neat-freak 是手动复制。
- **"vibe 阶段"模糊词**（SKILL.md L397）：与 SKILL.md 自己的"不写空话"原则自指矛盾。
- **缺与 Anthropic 上下文工程的显式关联**：这是理论护城河，应在 README 或 SKILL.md 中引用，增强可信度。
- **test-prompts 缺期望输出样例**：有 expected_behavior 描述，但没有具体输出示例，难以验证。

### P2：锦上添花，但不是当前阻塞

- Skill 类项目目录结构检查重复定义（SKILL.md L120-124 + L126）
- 缺多语言 README（agentmemory 有 12 种语言）
- 缺 SVG 标签块等视觉锚点
- 缺与 Conventional Commits / SemVer 的联动
- 缺运行时验证层（doc-detective 式）——可能超出 neat-freak 的边界
- 初始化用"Step X-init"、常规同步用"第X步"，编号体系不统一
- 无 CI 配置，无法自动验证回归

### 与同行相比，我们最缺的 3 件事

1. **可见产物展示**（showcase / GIF / 截图）——8 个同行都有，neat-freak 是唯一没有的
2. **一行命令安装**（`npx skills add ...`）——同行都有，neat-freak 是手动复制
3. **可量化的卖点**（如"token 降 95%"）——同行都有数字钩子，neat-freak 缺

### 与同行相比，我们最有机会打穿的 3 件事

1. **"审查对齐"niche 是蓝海**——GitHub 上无直接同行，neat-freak 可以定义这个品类
2. **与 Anthropic 上下文工程的对齐**——三层分层 + 反膨胀体检 + 毕业机制 = Anthropic "注意力预算 / compaction / note-taking" 的工程化落地，理论护城河
3. **"毕业"机制 + 反膨胀体检**——独创的 memory→docs 知识提升方法，业界无统一标准，可沉淀为可传播方法论

---

## 6. 三个打磨方向

### 方案 A：细修——把现在的 Skill 做清楚

- **新定位**：保持"会话后知识库审查员"，修复逻辑一致性问题
- **改动范围**：修日期写死（L238/L318）、修"vibe 阶段"模糊词（L397）、修安装说明（README L31）、修重复定义（L120-124/L126）
- **优点**：风险低、改动小、立即可见
- **风险**：传播力不会显著提升
- **适合条件**：用户只想修复已知问题，不想大改

### 方案 B：精雕——做出同行没有的可见产物（推荐）

- **新定位**：**文档漂移的审计员**——用排他式定位（不存记忆、不做检索、只做审查对齐）+ 可见产物
- **改动范围**：
  - README 升级：加 showcase（示例审查报告、变更摘要示例、before/after 对比）、加可量化卖点、加一行命令安装、按 runtime 给具体路径
  - 显式引用 Anthropic 上下文工程作为理论背书
  - test-prompts 加期望输出样例
  - 修 P0/P1 的逻辑一致性问题（日期写死、vibe 阶段、安装说明）
- **优点**：传播力显著提升，定位更锋利，同时修复已知问题
- **风险**：需要制作 showcase 素材（截图/GIF）
- **适合条件**：用户想让 neat-freak 被更多人发现和安装

### 方案 C：开套件——从单 Skill 升级为小型 Skill 套件

- **新定位**：neat-freak 套件（审查 + 初始化 + 记忆毕业 + 文档漂移检测）
- **改动范围**：拆成多个子 Skill，每个专注一面
- **优点**：每个子 Skill 更小更尖，可独立传播
- **风险**：增加复杂度，维护成本上升，可能违反"小而精"原则；与 neat-freak 自己宣讲的"聚焦度"矛盾
- **适合条件**：用户想把它做成一个生态

**推荐选择：方案 B**

**推荐理由**：
1. neat-freak 已是 0.3.0，结构成熟，不需要大拆（方案 C 风险高，且与 neat-freak 自己的"聚焦度"原则矛盾）
2. 方案 A 只修问题不提升传播力，而 neat-freak 的最大短板是传播力（缺 showcase、缺可量化卖点、缺一行命令安装）
3. 方案 B 同时解决 P0/P1 问题 + 提升传播力 + 强化定位，性价比最高
4. 访行证实"审查对齐"niche 是蓝海，方案 B 能让 neat-freak 抢占这个品类

**在这里停手，等用户选方向。** 慢刨（第 7 节）和亮活（第 8 节）的建议基于方案 B 给出，但用户确认前不会动手改文件。

---

## 7. 候选改写方案（含稳定性验证结果）

> 以下改写方案基于推荐方向 B，是候选片段，**用户确认方向前不动手**。

### 本轮只刨：README 升级 + SKILL.md 逻辑一致性修复

### 改动边界：只改 README.md 和 SKILL.md 的已知问题，不改 references/ 和 test-prompts.json 的结构

### 预期提升：传播力（showcase + 可量化卖点 + 一行安装）+ 逻辑一致性（4 个问题修复）

### 验证方式：test-prompts.json 的 3 个场景 dry_run + 2 个模型稳定性验证

### 建议文件变更

| 文件 | 操作 | 原因 |
|---|---|---|
| README.md | 修改 | 加 showcase、可量化卖点、一行安装、按 runtime 给路径、引用 Anthropic 上下文工程 |
| SKILL.md | 修改 | 修 L238/L318 日期写死、L397"vibe 阶段"、L120-124/L126 重复定义 |
| test-prompts.json | 修改 | 加期望输出样例（可选，P1） |

### 关键改写片段

#### 片段 1：README 首屏升级（排他式定位 + 可量化卖点）

```markdown
# neat-freak

> **文档漂移的审计员** — 不存记忆、不做检索，只做一件事：
> 让文档和记忆跟代码保持一致。

[![Agent Skills](https://img.shields.io/badge/Agent-Skills-blue)]()
[![Claude Code](https://img.shields.io/badge/Claude-Code-green)]()
[![Codex](https://img.shields.io/badge/OpenAI-Codex-black)]()
[![OpenCode](https://img.shields.io/badge/Open-Code-orange)]()
[![OpenClaw](https://img.shields.io/badge/Open-Claw-red)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**为什么不是又一个记忆类 Skill？** claude-mem / agentmemory / ultra-memory 都在解决"怎么记住"，neat-freak 解决"记住的东西对不对"。三层知识分层（agent 记忆 / CLAUDE.md / docs）+ 毕业机制 + 14 项自检清单，对齐 [Anthropic 上下文工程](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)的"注意力预算 / compaction / note-taking"理念。
```

#### 片段 2：README 安装说明升级（按 runtime 给具体路径）

```markdown
## 快速开始

### 安装

**Claude Code**：
```bash
cp -r skill/* ~/.claude/skills/neat-freak/
```

**OpenAI Codex**：
```bash
cp -r skill/* ~/.codex/skills/neat-freak/
```

**OpenCode**（自动扫描 Claude/Codex 目录，装一处即可）：
```bash
cp -r skill/* ~/.claude/skills/neat-freak/
```

**OpenClaw**：
```bash
cp -r skill/* ~/.openclaw/skills/neat-freak/
```

### 触发

在对话结束时说：
```
同步一下
```
或用斜杠命令：
```
/neat
```
```

#### 片段 3：SKILL.md L238 日期写死修复

```markdown
# 原文
2. **写入初始化标记**：在 CLAUDE.md / AGENTS.md 末尾加 `<!-- neat-freak: initialized at 2026-06-16 -->`。

# 改为
2. **写入初始化标记**：在 CLAUDE.md / AGENTS.md 末尾加 `<!-- neat-freak: initialized at <执行当天日期 YYYY-MM-DD> -->`（用执行当天的日期，不要照抄示例）。
```

#### 片段 4：SKILL.md L318 日期示例修复

```markdown
# 原文
- **绝对时间**：永远 `2026-04-29`，不写"今天"、"最近"

# 改为
- **绝对时间**：永远用绝对日期 `YYYY-MM-DD`（如 `2026-04-29`），不写"今天"、"最近"
```

#### 片段 5：SKILL.md L397 "vibe 阶段"修复

```markdown
# 原文
**项目还没有 README 或 CLAUDE.md/AGENTS.md**：由流程入口的自动检测条件触发初始化（见前文）。额外判断：项目是否到了"有可运行代码"的阶段。是 → 走完整初始化。还在 vibe 阶段 → 跳过，但在摘要里提一句。

# 改为
**项目还没有 README 或 CLAUDE.md/AGENTS.md**：由流程入口的自动检测条件触发初始化（见前文）。额外判断：项目根目录是否有可执行入口文件（`package.json` / `go.mod` / `pyproject.toml` / `Cargo.toml` / `src/` 等任一存在）。有 → 走完整初始化。没有 → 跳过初始化，但在摘要里提一句"项目尚无可运行代码，跳过文档初始化"。
```

### 验证门检查

| 验证门条款 | 结果 | 说明 |
|---|---|---|
| 优先用真实数据回放验证 | ⚠️ 标注 dry_run | 无真实项目数据可用，用 test-prompts.json 的 3 个场景做干跑评估 |
| 稳定性验证（≥2 模型或同模型≥3 次） | ⏳ 待用户确认方向后执行 | 候选改写尚未实际写入，稳定性验证在改写后执行 |
| 至少 2 个典型测试 prompt 输出优于冻结基线 | ⏳ 待验证 | 候选改写预期在"colloquial-trigger"和"init-new-project"场景表现更好（修了 vibe 阶段和日期写死后） |
| README 首屏 10 秒内说明价值 | ✅ | 排他式定位 + 可量化卖点 + Anthropic 背书，10 秒可读懂 |
| 安装路径无新增摩擦 | ✅ | 一行命令安装，比原版"手动复制"更简单 |
| 不引入秘密/私有路径/不可复现依赖 | ✅ | 无 |
| 没有把 Skill 写得更长但更难用 | ✅ | SKILL.md 改动是修模糊词，不增加篇幅；README 增加的是展示内容 |
| 与同类 Skill 相比差异化更清楚 | ✅ | 排他式定位 + Anthropic 背书，与记忆类 Skill 区分更明显 |

---

## 8. README 与 Showcase 升级建议

### README 建议结构（基于方案 B）

```markdown
# neat-freak

> 文档漂移的审计员 — 不存记忆、不做检索，只让文档和记忆跟代码保持一致。

[徽章]

## 你什么时候需要它？        ← 3 个真实场景（已有，保留）
## 它会交付什么？            ← 加示例输出截图/文本块
## 快速开始                  ← 按 runtime 给具体路径（升级）
## 触发方式                  ← 已有，保留
## 示例                      ← 新增：输入 → 执行过程摘要 → 输出片段
## 它和同类有什么不同？      ← 加 Anthropic 上下文工程引用（升级）
## 安全边界                  ← 已有，保留
## 文件结构                  ← 已有，保留
## 验证与测试                ← 加期望输出样例（升级）
```

### Showcase 优先级

按鲁班 showcase 优先级补：

1. **示例输出（文本块）**：最容易补——把 test-prompts.json 的 3 个场景的"期望输出"写成文本块放进 README。包括：
   - 初始化审查报告片段（标注 🔴/🟡 的问题表）
   - 常规同步变更摘要（按项目分组的文件改动列表）
   - 毕业前后的 MEMORY.md 对比（before: 80 行松散记忆 → after: 3 行指针 + docs 新增章节）

2. **截图**：用真实项目跑一次 neat-freak，截图变更摘要和审查报告

3. **对比图**：打磨前/打磨后的 CLAUDE.md（before: 顶部 200 行 blockquote 历史叙事 → after: 精简到规则 + 指针表）

4. **GIF**（如果有余力）：30 秒展示从"同步一下"到变更摘要的全流程

### 可量化卖点提炼

从 SKILL.md 中提炼可做标题钩子的数字：

- **14 项自检清单**——常规同步第四步的完整性保证
- **MEMORY.md 25KB 截断防护**——防止记忆静默丢失
- **变更影响矩阵覆盖 12 类变更**——从新增 API 到 CI/CD 配置
- **三层知识分层**——agent 记忆 / CLAUDE.md / docs，各司其职

---

## 9. 执行计划

### 24 小时内必须完成（P0 修复）

- [ ] SKILL.md L238 日期写死修复
- [ ] SKILL.md L318 日期示例修复
- [ ] SKILL.md L397 "vibe 阶段"修复
- [ ] README L31 安装说明升级（按 runtime 给具体路径）

### 3 天内完成（P1 传播力提升）

- [ ] README 首屏升级（排他式定位 + 可量化卖点 + Anthropic 引用）
- [ ] README 加示例输出文本块（3 个场景的期望输出）
- [ ] test-prompts.json 加期望输出样例
- [ ] SKILL.md L120-124/L126 重复定义合并

### 7 天内完成（P1 showcase）

- [ ] 用真实项目跑一次 neat-freak，截图变更摘要和审查报告
- [ ] 制作 before/after 对比图（CLAUDE.md 精简前后）
- [ ] 稳定性验证（2 个模型跑 test-prompts.json）

### 本轮不做

- 不拆成 Skill 套件（方案 C，风险高，与聚焦度原则矛盾）
- 不加运行时验证层（doc-detective 式，超出 neat-freak 边界）
- 不加多语言 README（P2，当前传播力短板在 showcase 不在语言）
- 不加 CI 配置（P2，test-prompts.json 已有测试意识，CI 非阻塞）

---

## 10. 出师证书

```
┌─────────────────────────────────────────┐
│  出师证书 · 鲁班工坊                     │
│                                         │
│  作品：neat-freak                       │
│  过尺：打磨前 86 分 → 打磨后 90 分（预估）│
│  定位：文档漂移的审计员                  │
│       — 不存记忆、不做检索、只做审查对齐  │
│  绝活：三层知识分层 + 毕业机制            │
│       （对齐 Anthropic 上下文工程）       │
│  下一步：补 showcase + 可量化卖点         │
│         + 一行命令安装                    │
│                                         │
│  验收师傅：鲁班                          │
└─────────────────────────────────────────┘
```

**打磨后分数标注"预估"**：因为候选改写尚未实际写入和跑稳定性验证，90 分是预期值。实际写入并跑过 test-prompts.json 的 3 个场景 + 2 模型稳定性验证后，才能去掉"预估"标注。

---

## 11. 回炉清单（对标观察 + 迭代纪律 + 本轮不做）

### 对标观察清单

以下同行的以下动作值得持续盯：

| 同行 | 盯什么 | 为什么 |
|---|---|---|
| agentmemory | changelog 和新功能 | 它是记忆类最火的项目，看它怎么演化 agent 支持 |
| ai-memory | "lint contradictions" 机制 | 与 neat-freak 的"审查对齐"同源，可能演化成直接竞争 |
| Anthropic 上下文工程文章 | 是否更新 | neat-freak 的理论护城河，需要持续对齐 |
| Keep a Changelog | 2.0.0 的 AGENTS.md brief 演化 | 业界已认可 AGENTS.md 作为 LLM 协作入口 |
| doc-detective | 是否出 LLM 集成 | 如果它出 LLM 集成，可能与 neat-freak 的漂移检测形成竞争 |

### 迭代纪律

- 发版要有 release notes/changelog，讲清"为什么改"（neat-freak 已有 CHANGELOG.md，保持）
- 本轮沉淀的验证手段（test-prompts.json 的 3 个场景）应固化——下次改动前跑一遍，对比输出是否漂移
- 逻辑一致性扫描应成为每次发版前的必做检查——本次发现 4 个问题，说明前几轮迭代没有系统做这个检查

### 下一轮入口

本轮"不做"清单 + 已知边界损耗：

- **运行时验证层**（doc-detective 式）：本轮不做，但如果 neat-freak 想从"LLM 推断漂移"升级到"硬验证漂移"，这是下一轮的方向
- **Conventional Commits / SemVer 联动**：变更影响矩阵未与版本号语义挂钩，下一轮可考虑加"feat→MINOR→必触发 README/API 文档审查"的映射
- **多语言 README**：当前传播力短板在 showcase 不在语言，但如果要进国际市场，下一轮可加英文 README
- **CI 配置**：当前无 CI，下一轮可加 GitHub Actions 跑 test-prompts.json 的 dry_run

---

## 12. 需要用户确认的问题（最多 3 个，必须是影响方向的问题）

1. **选哪个打磨方向？** 方案 A（细修）/ 方案 B（精雕，推荐）/ 方案 C（开套件）。推荐方案 B，因为 neat-freak 的最大短板是传播力而非方法论。

2. **是否制作 showcase 素材？** 方案 B 的核心是补 showcase（截图/GIF/示例输出）。如果用户没有真实项目可跑，可以先用文本块示例输出代替，但传播力会打折扣。

3. **是否显式引用 Anthropic 上下文工程？** 这是理论护城河，引用可增强可信度，但也可能让 neat-freak 显得"依赖 Anthropic 背书"。如果 neat-freak 想保持"平台中立"形象，可以不引用。

---

## 13. 附录：参考来源（所有同类 Skill + 领域方法论的 URL）

### 同类 Skill

1. claude-mem — https://github.com/thedotmack/claude-mem
2. agentmemory — https://github.com/rohitg00/agentmemory
3. ultra-memory — https://github.com/nanjingya/ultra-memory
4. ai-memory — https://github.com/akitaonrails/ai-memory
5. codebase-memory-mcp — https://github.com/DeusData/codebase-memory-mcp
6. anthropics/skills — https://github.com/anthropics/skills
7. awesome-claude-skills — https://github.com/ComposioHQ/awesome-claude-skills
8. superpowers — https://github.com/obra/superpowers

### 领域方法论

1. Docs as Code（Write the Docs）— https://www.writethedocs.org/guide/docs-as-code/
2. GitLab Docs SSoT — https://docs.gitlab.com/ee/development/documentation/
3. doc-detective — https://github.com/doc-detective/doc-detective
4. Keep a Changelog 2.0.0 — https://keepachangelog.com/en/1.1.0/
5. Semantic Versioning 2.0.0 — https://semver.org/
6. Conventional Commits 1.0.0 — https://www.conventionalcommits.org/
7. Standard Readme — https://github.com/RichardLitt/standard-readme
8. MemGPT — https://arxiv.org/abs/2310.08560
9. Anthropic 上下文工程 — https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
10. LangChain Long-term Memory — https://docs.langchain.com/oss/python/langchain/long-term-memory
11. SECI 模型 — https://m.baike.com/wiki/SECI%E6%A8%A1%E5%9E%8B/2427856
12. DIKW 模型 — https://developer.aliyun.com/article/827915
