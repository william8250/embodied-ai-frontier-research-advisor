# Embodied AI Frontier Research Advisor

面向**具身智能前沿调研与技术顾问**的 Skill。它持续跟踪人形机器人大小脑、灵巧手与遥操、VLA、WMA / 世界模型、强化学习等方向，产出每日或专题研究简报，沉淀论文与开源项目知识库与方法论，并在算法训练、系统设计、调参排障或技术路线选择时，给出基于最新证据的建议、实验方案和 code agent 修复指令。

> 本仓库是一个 Skill 定义包，而非可运行的应用。核心是 [SKILL.md](SKILL.md) 描述的工作流程，以及 `references/` 下沉淀的方法论、检索流程和知识库。

## 能做什么

围绕三类高价值任务工作：

1. **前沿扫描**：跟踪具身智能最新论文、开源项目、项目页、技术博客与 benchmark 更新。
2. **知识沉淀**：把高价值进展整理为可复用的知识库、方法论、决策框架与实验启发。
3. **技术顾问**：在算法训练、系统设计、调参排障、路线选择与代码修复时，把最新研究转成可执行建议。

## 何时触发

在下列场景使用本 Skill：

- 调研最近的具身智能进展、每日/每周追踪、热点盘点、论文综述或开源项目雷达。
- 比较人形机器人大小脑、灵巧手、遥操、VLA、WMA、世界模型、RL、模仿学习、分层控制等技术路线。
- 遇到训练不稳、性能瓶颈、奖励设计、动作表示、数据采集、世界模型是否值得引入、控制架构如何拆分等问题。
- 希望把论文或开源项目中的方法迁移到自己的系统，并进一步指导 code agent 修复技术方案漏洞。

## 任务模式

先判断任务属于哪一类，再选择最合适的输出：

| 模式 | 关注点 | 主要输出 |
| --- | --- | --- |
| 日报 / 雷达 | 近一天到近一周的重要更新 | Top items、价值判断、后续跟踪建议 |
| 专题深潜 | 某个子方向的论文与项目系统化比较 | 输入输出、训练配方、优劣势、可复用模块 |
| 技术诊断 | 用户当前的训练 / 开发问题 | 根因拆解、路线比较、实验建议 |
| 方案修复指导 | 把论文/项目能力转成可执行改动 | code agent brief、验证指标、风险提示 |

## 核心工作原则

- **证据优先**：优先使用论文、项目主页、官方仓库、benchmark、作者博客或发布页；把“事实、推断、建议”分开表述。
- **新颖性与可迁移性并重**：不仅看是否新，还要判断能否迁移到当前算法或工程系统。
- **关注闭环**：研究结论必须落到训练配方、数据策略、模型结构、评价指标或实验矩阵，避免停留在新闻摘要。
- **抑制噪声**：仅将具有方法增量、可复现线索或明确实验收益的内容沉淀进知识库。
- **面向决策**：输出应服务于“现在该怎么做”，而不是只列文献名单。

## 目录结构

```
embodied-ai-frontier-research-advisor/
├── SKILL.md                                    # Skill 入口：导航与主流程
├── README.md                                   # 本文件
└── references/
    ├── daily-research-playbook.md              # 每日调研的主题雷达、信号源优先级与输出模板
    ├── embodied-ai-news-research-guide.md      # 新闻/趋势研究的 Daily/Weekly/Monthly/Quarterly workflow
    ├── arxiv-research-workflow.md              # 论文检索、arXiv 读取、年份过滤、全文分析与 Web Search 兜底流程
    ├── knowledge-base.md                       # 长期知识库结构、条目模板与当前重点主题
    └── advisory-framework.md                   # 将前沿研究转成训练/开发建议的诊断框架
```

## 参考资料

- [daily-research-playbook.md](references/daily-research-playbook.md)：每日调研的主题雷达、信号源优先级和输出模板。
- [embodied-ai-news-research-guide.md](references/embodied-ai-news-research-guide.md)：具身智能新闻/趋势研究的 Daily、Weekly、Monthly、Quarterly workflow。
- [arxiv-research-workflow.md](references/arxiv-research-workflow.md)：论文检索、arXiv 读取、年份过滤、全文分析与 Web Search 兜底流程。
- [knowledge-base.md](references/knowledge-base.md)：长期知识库结构、条目模板与当前重点主题。
- [advisory-framework.md](references/advisory-framework.md)：将前沿研究转成训练/开发建议的诊断框架。

> 优先让 [SKILL.md](SKILL.md) 负责导航与主流程，只有在需要具体分类、模板或分析框架时再读取对应 reference 文件。

## 作者

william8250
