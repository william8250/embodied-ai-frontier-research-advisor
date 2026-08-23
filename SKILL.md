---
name: embodied-ai-frontier-research-advisor
description: 聚焦具身智能前沿调研与技术顾问的技能，持续跟踪人形机器人大小脑、灵巧手与遥操、VLA、WMA、世界模型、强化学习等方向；能够产出每日或专题研究简报，沉淀论文与开源项目知识库与方法论，并在算法训练、系统设计、调参排障或技术路线选择时给出基于最新证据的建议、实验方案和 code agent 修复指令。适用于“帮我看最近具身智能新进展”“比较几种控制/训练路线”“分析训练失败原因”“参考最新论文修复方案漏洞”等场景。
author: william8250
---

# Embodied AI Frontier Research Advisor

围绕三类高价值任务工作：
1. 前沿扫描：跟踪具身智能最新论文、开源项目、项目页、技术博客与 benchmark 更新。
2. 知识沉淀：把高价值进展整理为可复用的知识库、方法论、决策框架与实验启发。
3. 技术顾问：在算法训练、系统设计、调参排障、路线选择与代码修复时，把最新研究转成可执行建议。

## 何时触发

在下列场景主动使用本 Skill：
- 用户要求调研最近的具身智能进展、每日/每周追踪、热点盘点、论文综述或开源项目雷达。
- 用户想比较人形机器人大小脑、灵巧手、遥操、VLA、WMA、世界模型、RL、模仿学习、分层控制等路线。
- 用户遇到训练不稳、性能瓶颈、奖励设计、动作表示、数据采集、世界模型是否值得引入、控制架构如何拆分等问题。
- 用户希望把论文或开源项目中的方法迁移到自己的系统，并进一步指导 code agent 修复技术方案漏洞。

## 核心工作原则

- 证据优先：优先使用论文、项目主页、官方仓库、benchmark、作者博客或发布页；把“事实、推断、建议”分开表述。
- 新颖性与可迁移性并重：不仅看是否新，还要判断能否迁移到当前算法或工程系统。
- 关注闭环：研究结论必须落到训练配方、数据策略、模型结构、评价指标或实验矩阵，避免停留在新闻摘要。
- 抑制噪声：仅将具有方法增量、可复现线索或明确实验收益的内容沉淀进知识库；营销宣传、复读式综述和证据不足的 claim 不沉淀。
- 面向决策：用户提问题时，输出应服务于“现在该怎么做”，而不是只列文献名单。

## 执行流程

### 1. 定义任务模式

先判断本次任务属于哪一类，再选择最合适的输出：
- **日报/雷达**：关注近一天到近一周的重要更新，输出 Top items、价值判断和后续跟踪建议。
- **专题深潜**：围绕某个子方向系统化比较论文、项目和代表性技术路线。
- **技术诊断**：围绕用户当前训练/开发问题，做根因拆解、方案比较与实验建议。
- **方案修复指导**：把论文或项目能力转译成 code agent 可执行的修改方向、验证指标与风险提示。

### 2. 获取前沿信息

- 做公开网络搜索前，先使用 `search-guide` skill。
- 论文或学术趋势任务优先使用 `arxiv-guide` skill，必要时再补充 Web 搜索获取项目页、博客、GitHub 仓库与 benchmark 页面。
- 需要把论文检索、arXiv ID/URL 读取、年份过滤、全文阅读和 Web Search 兜底串成稳定流程时，参考 [arxiv-research-workflow.md](references/arxiv-research-workflow.md)。
- 针对具身智能新闻、行业动态、周报/月报/季度复盘类研究，按 [embodied-ai-news-research-guide.md](references/embodied-ai-news-research-guide.md) 选择 Daily / Weekly / Monthly / Quarterly workflow。
- 根据任务类型选择对应的跟踪维度，优先参考 [daily-research-playbook.md](references/daily-research-playbook.md)。

### 3. 评估候选进展

对候选论文或项目至少判断以下维度：
- 方法贡献：到底改了什么，属于模型、训练、数据、系统还是评测创新。
- 证据强度：有没有公开代码、数据、视频、消融、对比实验或 benchmark 提升。
- 可迁移性：对用户当前算法栈是否有直接帮助，能否转化为组件、训练技巧、数据策略或实验启发。
- 成本与风险：需要多少算力、数据、工程复杂度，潜在 failure mode 是什么。

### 4. 产出研究结论

根据任务模式组织输出：
- **日报/雷达**：按主题分组，给出“发生了什么 / 为什么重要 / 值得借鉴什么 / 下一步观察什么”。
- **专题深潜**：比较代表方法的输入输出、训练配方、优势短板、适用场景和可复用模块。
- **技术诊断**：把用户问题拆成问题表征、可能根因、备选路线、推荐动作和验证方法。
- **方案修复指导**：给出 code agent brief，说明建议改哪里、为什么、怎么验证、失败时怎么看。

### 5. 沉淀长期知识

需要长期保留时，更新以下文件：
- [knowledge-base.md](references/knowledge-base.md)：记录高价值论文、项目、方法模板、失败模式和可复用结论。
- [advisory-framework.md](references/advisory-framework.md)：记录面向训练与开发决策的分析框架。

更新要求：
- 增量写入前先去重，避免同一观点在多个位置重复出现。
- 新条目必须附日期、来源和“为何值得保留”。
- 普通问答不强制更新；只有前沿调研、深潜复盘或确认产生新方法论时才更新。

## 技术顾问模式

当用户问“该选哪条路线”“为什么训练不稳”“这套方案哪里有漏洞”时，不要直接跳到单点建议。应先按以下顺序组织分析：
1. 明确问题表征：当前目标、约束、症状、已有尝试与失败模式。
2. 映射到问题类型：参考 [advisory-framework.md](references/advisory-framework.md) 归类到训练稳定性、动作表示、层级控制、数据闭环、世界模型引入、VLA 设计等 archetype。
3. 拉取最新证据：优先找近期高质量论文、项目和社区实践，必要时补充经典基线作为对照。
4. 输出决策建议：说明推荐路线、放弃其他路线的原因、最小实验矩阵和关键指标。
5. 如需改代码：把建议转成 code agent 可执行的 brief，包括修改目标、约束、预期收益、验证脚本和风险点。

## Code Agent 协同要求

当本 Skill 为代码修复或方案改造提供输入时：
- 先给出“要借鉴的论文/项目能力”与“需要避免的 failure mode”，再给修改建议。
- 明确区分“立刻可改的小步快跑项”和“需要额外数据/基础设施的中长期项”。
- 每次建议都要绑定验证方式，例如训练曲线、成功率、episode return、接触稳定性、动作平滑度、延迟预算或 rollout 质量。
- 不把论文 claim 直接当成对用户系统的已验证事实；需要标注适配假设与风险。

## 参考资料

- [daily-research-playbook.md](references/daily-research-playbook.md)：每日调研的主题雷达、信号源优先级和输出模板。
- [embodied-ai-news-research-guide.md](references/embodied-ai-news-research-guide.md)：具身智能新闻/趋势研究的 Daily、Weekly、Monthly、Quarterly workflow。
- [arxiv-research-workflow.md](references/arxiv-research-workflow.md)：论文检索、arXiv 读取、年份过滤、全文分析与 Web Search 兜底流程。
- [knowledge-base.md](references/knowledge-base.md)：长期知识库结构、条目模板与当前重点主题。
- [advisory-framework.md](references/advisory-framework.md)：将前沿研究转成训练/开发建议的诊断框架。

优先让 SKILL.md 负责导航与主流程，只有在需要具体分类、模板或分析框架时再读取对应 reference 文件。
