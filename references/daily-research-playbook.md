# Daily Research Playbook

## 目标

把“最新具身智能动态”转成高信噪比的研究输入，而不是信息流搬运。每轮调研都围绕以下四个问题：
1. 最近出现了什么值得关注的新方法或新项目？
2. 它解决了哪个旧痛点，是否真的带来增量？
3. 哪些部分可以迁移到训练或系统设计里？
4. 哪些内容只是热点噪声，不值得进入长期知识库？

## 主题雷达

### 1. 人形机器人大小脑 / 分层智能
- 关键词：hierarchical control、high-level planner、low-level controller、whole-body control、locomotion-manipulation coupling、policy composition
- 重点观察：任务拆分是否合理、上下层接口设计、时延容忍度、闭环鲁棒性、是否兼顾 locomotion 与 manipulation
- 典型借鉴点：任务层级定义、planner-controller 接口、动作抽象、失败恢复机制

### 2. 灵巧手与遥操
- 关键词：dexterous hand、teleoperation、retargeting、tactile、bimanual、human demonstration、data engine
- 重点观察：数据采集质量、遥操接口、示教到策略的蒸馏路径、接触建模、动作表达精度
- 典型借鉴点：示教数据清洗、retargeting、模仿学习配方、触觉/视觉融合、双手协同约束

### 3. VLA / 具身大模型
- 关键词：VLA、vision-language-action、foundation policy、multimodal planning、instruction following、action tokenizer
- 重点观察：预训练数据来源、动作 token 设计、长时序 credit assignment、泛化边界、推理延迟
- 典型借鉴点：视觉编码器选择、语言条件注入、动作离散化/连续化、预训练到微调链路

### 4. WMA / 世界模型 / 可预测表示
- 关键词：world model、latent dynamics、predictive control、video prediction、action model、planning in latent space
- 重点观察：世界模型是用于生成、评估、规划还是辅助表征；rollout fidelity 是否足够支撑控制；训练代价是否合理
- 典型借鉴点：latent rollout、model-based imagination、辅助损失、offline pretraining、规划-控制闭环

### 5. RL / 模仿学习 / 动作先验
- 关键词：RL、PPO、SAC、offline RL、imitation learning、motion prior、diffusion policy、hierarchical RL
- 重点观察：稳定性、样本效率、奖励鲁棒性、动作平滑度、与演示数据或 world model 的组合方式
- 典型借鉴点：奖励分解、curriculum、动作空间设计、expert prior、离线到在线桥接

### 6. 仿真、数据与评测基础设施
- 关键词：simulator、benchmark、dataset、data engine、evaluation protocol、sim-to-sim transfer
- 重点观察：复现实验是否透明、是否有标准 benchmark、数据规模与质量、算力成本、工程复杂度
- 典型借鉴点：基准任务、评测协议、数据配方、训练吞吐优化、系统可观测性

## 信号源优先级

每轮调研优先覆盖下面三类证据，至少命中两类再考虑写入长期知识库：
1. **论文 / 技术报告**：arXiv、会议论文、官方 tech report
2. **项目与代码**：GitHub 仓库、项目主页、作者博客、演示视频、release note
3. **评测与社区证据**：benchmark、对比实验、复现讨论、issue / discussion 中的关键信息

优先顺序：
- 有公开代码 + 实验细节 + 项目页 > 只有论文摘要
- 有 benchmark / 消融 > 只有 demo 视频
- 有复现线索 > 只有概念包装

## 候选条目打分

使用 1~5 分快速评估，帮助决定是否深挖：

| 维度 | 判断问题 |
| --- | --- |
| 新颖性 | 是否真正引入了新的训练、模型、数据或系统机制？ |
| 证据强度 | 是否提供代码、数据、消融、benchmark 或清晰实验？ |
| 可迁移性 | 是否可以迁移到人形控制、遥操、VLA、世界模型或 RL 实践？ |
| 成本可控性 | 算力、数据、工程复杂度是否在可接受范围？ |
| 方法论价值 | 即便不直接复现，是否能带来新的设计视角？ |

建议：
- 总分高且可迁移性高：进入深潜 + 写入知识库
- 新颖性高但证据弱：保留观察，不急于沉淀
- 热度高但方法论弱：仅在日报中点到，不写入长期知识库

## 日报输出模板

### A. 今日 Top Updates
对每条更新使用四段式：
- **发生了什么**：一句话说明新论文/新项目/新结果
- **为什么重要**：指出它解决的关键瓶颈或带来的范式变化
- **能借鉴什么**：提取可以迁移的模型、训练、数据或系统思想
- **下一步跟踪什么**：代码、benchmark、失败案例、复现线索或对比实验

### B. 今日重点深潜（可选 1~2 条）
- 方法摘要
- 核心训练/数据/架构设计
- 适用边界与风险
- 对当前算法栈的潜在价值
- 值不值得投入复现

### C. 今日方法论更新
- 哪些旧判断被强化、修正或推翻
- 是否需要更新 [knowledge-base.md](knowledge-base.md) 或 [advisory-framework.md](advisory-framework.md)

## 深潜时的必答问题

选定一篇论文或一个项目深挖时，至少回答：
1. 方法对象是什么：控制、感知、规划、世界模型还是数据引擎？
2. 关键设计是什么：损失、架构、动作表示、训练流程、数据采集还是评测方式？
3. 相比主流基线多了什么，少了什么？
4. 能否拆成可复用模块，而不是整体照搬？
5. 迁移到当前系统时最可能踩的坑是什么？

## 不要做的事

- 不把社交媒体传播热度等同于技术价值。
- 不把“多模态/端到端/通用”这类营销词直接当创新点。
- 不在没有实验细节或代码线索的情况下给出过度确定的复现承诺。
- 不只做论文摘要摘抄，要始终问“能指导什么决策”。
