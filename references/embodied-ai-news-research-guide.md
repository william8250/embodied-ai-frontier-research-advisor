# Embodied AI News Research Guide

本文件根据 `embodied-ai-news` 的 `references/workflow.md` 整理而成，用于把具身智能资讯聚合流程作为 research-guide 风格的执行规范接入 `embodied-ai-frontier-research-advisor`。

## 目标

将公开的具身智能与机器人资讯转化为可执行的每日、每周、每月和季度研究流程。覆盖机器人媒体、arXiv、公司博客、开源项目、部署动态、融资并购、政策安全与中国生态等来源，最终产出结构化简报、深度分析和趋势报告。

## 系统文件映射

原始 workflow 将信息系统拆成四类文件：

| 文件 | 作用 | 在本 Skill 中的对应方式 |
| --- | --- | --- |
| `news_sources.md` | 确定从哪里找信息 | 对应信号源优先级与来源分层 |
| `search_queries.md` | 确定如何搜索信息 | 对应日/周/月/季度的查询策略 |
| `output_templates.md` | 确定输出格式 | 对应简报、深潜、趋势报告模板 |
| `workflow.md` | 确定什么时候按什么顺序执行 | 本文件沉淀为 research-guide 流程 |

执行顺序是：搜索发现 → 来源浏览与验证 → 分类优先级排序 → 按模板生成输出。

## Daily Workflow：每日简报（约 30 分钟）

目标是覆盖过去 24 小时的高价值更新，默认输出标准简报；时间紧张时输出简版。

### Step 1：Search & Discover（约 10 分钟）

按以下 5 类查询依次搜索，每类扫描前 10 条结果，初步收藏相关 URL：

| 查询焦点 | 动作 |
| --- | --- |
| General embodied AI news | 扫描综合具身智能新闻 |
| Foundation model / algorithm news | 收藏论文、模型发布与算法公告 |
| Key company names | 关注重点公司 demo、产品与进展 |
| Funding & startup news | 捕捉融资、创业公司和并购动态 |
| Core media sites | 扫描 The Robot Report、IEEE Spectrum 等核心媒体标题 |

产出：10–20 个原始候选 URL。

### Step 2：Browse Priority Sources（约 10 分钟）

优先浏览核心媒体与公司博客/社媒来源：

| 来源 | 动作 | 建议时间 |
| --- | --- | --- |
| The Robot Report | 扫描首页头条 | 2 分钟 |
| IEEE Spectrum Robotics | 扫描最新文章 | 2 分钟 |
| TechCrunch Robotics | 检查融资与发布新闻 | 1 分钟 |
| Tesla AI / Optimus 相关渠道 | 检查 Optimus 更新 | 1 分钟 |
| Figure AI / 1X / Unitree 等公司渠道 | 检查新 demo 与公告 | 2 分钟 |
| QbitAI / 量子位等中文科技媒体 | 扫描中国生态新闻 | 2 分钟 |

产出：新增 5–10 个 URL，并完成去重。

### Step 3：Classify & Prioritize（约 5 分钟）

将候选故事归入以下类别：

| 类别 | 关注点 | 优先级标准 |
| --- | --- | --- |
| Major Announcements | 新产品、重大 demo、范式变化 | 是否可能改变行业判断 |
| Foundation Models & Algorithms | 新模型、SOTA、开源发布 | 是否有方法增量与可复现线索 |
| Hardware & Platforms | 新机器人、部件突破、规格升级 | 是否改变成本、能力或可靠性 |
| Deployments & Commercial | 客户部署、真实场景落地 | 是否有规模、任务和客户信息 |
| Simulation & Infrastructure | 仿真平台、benchmark、数据集 | 是否改善训练与评测闭环 |
| Funding & M&A | 融资、收购、IPO | 是否反映资本与产业信号 |
| Policy, Safety & Ethics | 监管、安全标准、出口控制 | 是否改变研发或商业化约束 |
| China Ecosystem | 中国公司、政策、供应链 | 是否体现区域生态变化 |

优先级规则：

1. 每日只选 1 条最重要新闻作为 lead story。
2. 超过 3 个独立来源覆盖的事件优先纳入。
3. 跳过无实质内容的新闻稿、重复报道和弱相关内容。
4. 每日简报目标控制在 5–8 条故事。

### Step 4：Generate Output（约 5 分钟）

每条故事至少包含：

- Headline
- 一句话 Summary
- 2–3 个 Key Points
- 领域元数据：Robot/Platform、Tech Stack、Model Type、Hardware Type、Deployment Scale、Open Source status 等，按类别选择
- Impact：1–2 句话说明影响
- Source + Date
- Link

发布前检查：链接可访问、日期准确、无重复故事、Key Takeaways 有 3 条、Daily Pulse stats 可填则填。

## Weekly Workflow：每周深度分析（约 90 分钟）

目标是将一周内的简报、论文、商业部署与区域生态整合成深度分析。

1. **聚合一周日报（10 分钟）**
   - 回顾 5 份日报。
   - 找出最具长期影响的 Top 3 故事。
   - 标记跨多日演变的 developing stories。
   - 标记值得深潜的主题。
2. **Research Deep Dive（30 分钟）**
   - 检索 arXiv 机器人/具身智能论文。
   - 跟踪 diffusion policy、world model、sim-to-real、generalist policy 等主题。
   - 检查开源代码、模型、数据集与 benchmark 发布。
   - 论文优先级考虑：是否被研究者讨论、是否来自顶级实验室、是否提出 benchmark 或 SOTA、是否开源。
3. **Commercial & Deployment Tracking（20 分钟）**
   - 跟踪公司 → 客户 → 规模 → 任务的部署信息。
   - 记录融资金额、估值、投资方、合作与并购。
   - 关注供应链、组件、制造能力变化。
4. **China Ecosystem Check（15 分钟）**
   - 检查 Unitree、AGIBOT、UBTECH、Galbot、Fourier 等中国公司。
   - 扫描 QbitAI、Synced Review 等中文来源。
   - 关注政策、补贴、标准、产业园、供应链与出口控制。
5. **Generate Weekly Deep Dive（15 分钟）**
   - 输出 benchmark / performance 表。
   - 补充 expert reactions。
   - 给出本周最大事件、3 个 emerging trends、技术收敛图谱、未来观察点。
   - 汇总 Daily Pulse 周度统计。

## Monthly Workflow：月度趋势报告与系统维护（约 3 小时）

### Part A：Monthly Trend Report（约 2 小时）

1. 回顾所有周报，提取 Top 5 月度故事、反复出现的主题和意外变化。
2. 选择 2–3 个主题深潜，可选主题包括：
   - Model Architecture Trends：VLA、Diffusion、World Model 等路线变化。
   - Hardware Race：平台发布、规格、价格与硬件能力。
   - Deployment Scoreboard：部署规模、行业与任务。
   - Funding Landscape：融资总额、估值、新进入者与跟投。
   - China vs. US：能力差距、政策差异、供应链动态。
   - Open Source Momentum：开源发布与社区采用。
3. 输出月报结构：Executive Summary、Top 5 Stories、2–3 个 Thematic Deep Dive、Funding & Deal Tracker、Deployment Tracker、Paper Highlights、What to Watch Next Month、Monthly Statistics Dashboard。

### Part B：System Maintenance（约 1 小时）

- 更新来源：增加新来源，移除低质量或失活来源，调整 source tier。
- 更新搜索：加入新公司名、新技术词，淘汰低信噪比 query，更新会议年份。
- 更新模板：按新类别补充元数据字段，调整分类名称。
- 更新流程：按实际执行情况修正时间估计、步骤与重点来源。

## Quarterly Workflow：季度战略复盘（半天）

1. **Conference Season Alignment**：按季度关注 CES、NVIDIA GTC、ICRA、Google I/O、Automate、RSS、RoboCup、WRC、IROS、CoRL、NeurIPS 等事件，加入会议专属查询并预判公司发布节奏。
2. **Competitive Landscape Update**：更新公司追踪表，包括最新机器人、代际、部署量、融资、估值与关键技术。
3. **Technology Roadmap Review**：评估双足行走、灵巧操作、语言条件任务执行、通用多任务策略、长时家庭自治等能力状态、阻塞点和领先路线。
4. **System Overhaul**：全面复盘来源、查询、模板和流程，归档过时内容，输出一页季度 embodied AI 状态总结。

## 快速选择：什么时候用哪个 Workflow

| 节奏 | 时间 | 主要输出 | 适用场景 |
| --- | --- | --- | --- |
| Daily | 30 分钟 | Daily Briefing | 用户要最近 24 小时动态、每日雷达、快速扫描 |
| Weekly | 90 分钟 | Weekly Analysis | 用户要本周总结、趋势判断、论文与商业综合分析 |
| Monthly | 3 小时 | Monthly Trend Report + System Update | 用户要月度趋势、行业格局、系统性沉淀 |
| Quarterly | 半天 | Strategic Review + System Overhaul | 用户要季度复盘、竞争格局、技术路线图 |

## 自动化机会

可自动化的环节：

| 任务 | 方法 | 难度 |
| --- | --- | --- |
| 查询执行 | Google Alerts、RSS、定制脚本 | 低 |
| arXiv 论文监控 | Semantic Scholar alerts、arxiv-sanity | 低 |
| 社媒监控 | X/Twitter lists、研究者列表 | 低 |
| 故事去重 | URL 匹配、标题相似度 | 中 |
| 分类打标 | LLM 分类提示词 | 中 |
| 模板填充 | LLM 结构化输出 | 中 |
| 趋势检测 | 关键词频率、时间序列分析 | 高 |

推荐自动化栈：

1. Ingestion：Google Alerts、RSS Reader、Semantic Scholar Alerts、X/Twitter Lists。
2. Processing：LLM 分类/摘要/元数据抽取、URL 与标题去重、source tier × recency × discussion volume 优先级评分。
3. Output：模板渲染、分发、归档到可检索数据库。

## 常见问题处理

| 问题 | 常见原因 | 处理方式 |
| --- | --- | --- |
| 结果太少 | 查询过窄 | 扩大日期范围，使用更宽泛关键词，检查更多来源 |
| 结果太多 | 查询过宽 | 增加排除词，缩小日期范围，加入领域术语 |
| 中国新闻缺失 | 只用了英文查询 | 加中文关键词，直接检查量子位、机器之心、Synced 等来源 |
| 公司博客过时 | 发布频率低 | 依赖社媒与媒体二次报道补齐 |
| 重复故事太多 | 多家媒体报道同一事件 | 按主题去重，保留信息最完整来源 |
| 难以判断论文重要性 | 新预印本缺少引用 | 用研究者讨论量、作者/机构、代码/benchmark 状态作为代理信号 |
| 输出太长 | 纳入故事过多 | 使用简版格式，提高纳入门槛，控制 Top 5 |

## 与本 Skill 的结合方式

- 日报/雷达任务优先使用 Daily Workflow，并结合 [daily-research-playbook.md](daily-research-playbook.md) 的主题雷达与候选打分。
- 周报/月报/季度复盘任务按本文件选择对应节奏，再结合 [knowledge-base.md](knowledge-base.md) 和 [advisory-framework.md](advisory-framework.md) 做长期沉淀与决策转译。
- 论文相关部分仍遵循 [arxiv-research-workflow.md](arxiv-research-workflow.md) 的 arXiv 优先原则。
- 当任务需要大范围多来源深挖时，使用 `research-guide` skill 的黑板协议组织研究过程；本文件负责规定 embodied AI 新闻/趋势类研究的来源、节奏、分类和输出要求。
