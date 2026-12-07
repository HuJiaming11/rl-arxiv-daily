---
layout: default
---

<style>
  /* 控制整个页面的最大宽度，提升大屏幕阅读体验 */
  body {
    max-width: 2200px;
    margin: 0 auto;
    padding: 20px;
  }
  table {
    table-layout: fixed;
    width: 100%;
  }
  table th, table td {
    word-wrap: break-word;
    padding: 8px;
    vertical-align: top;
  }
  /* 根据表格列数（共6列）设置宽度比例 */
  table th:nth-child(1), table td:nth-child(1) { width: 5%; }  /* 发布日期 */
  table th:nth-child(2), table td:nth-child(2) { width: 15%; }  /* 标题 */
  table th:nth-child(3), table td:nth-child(3) { width: 10%; }  /* 作者 */
  table th:nth-child(4), table td:nth-child(4) { width: 5%; }   /* PDF */
  table th:nth-child(5), table td:nth-child(5) { width: 5%; }   /* 代码 */
  table th:nth-child(6), table td:nth-child(6) { width: 60%; }  /* 摘要（最后一列） */
</style>

## Updated on 2026.12.07
> Usage instructions: [here](./docs/README.md#usage)

## Reinforcement Learning

| Publish Date | Title | Authors | PDF | Code | 摘要 |
|:---------|:-----------------------|:---------|:------|:------|:-------------------------------------|
|**2026-12-03**|**StyleWarp: Phase-Aligned Gait Models for Stylized, Velocity-Controllable Robot Locomotion**|David Müller et.al.|[2612.06111](http://arxiv.org/abs/2612.06111)|null|<think> 好的，我现在需要处理用户的查询，帮他精简总结这篇论文。首先，用户的要求很明确，要严格按照【问题】【方法】，总字数控制在300字以内，突出核心创新点，避免技术细节，并且直接输出总结内容，所有内容在同一行内，不能换行，也不能有其他解释。  首先，我得仔细阅读用户提供的论文摘要，理解其核心内容。论文标题是StyleWarp: Phase-Aligned Gait Models for Stylized, Velocity-Controllable Robot Locomotion。摘要里提到，现有的方法在处理稀疏的动画师提供的几段步态周期数据时存在问题，比如运动混合在步态对齐不佳时效果差， procedural gait generators需要特定形态，而对抗模仿学习在遇到未见过的速度命令时风格会退化。因此，他们提出了StyleWarp框架，分两阶段：第一阶段用编码器-解码器的步态模型，结合学习的相位扭曲，将稀少的步态周期及其接触时间对齐，生成连续速度命令的动力学参考；第二阶段用强化学习政策，根据模型的潜在代码跟踪这些参考。实验显示在三种不同形态的机器人上，他们的方法比现有方法更有效，并在真实世界中验证，还能用少量步态周期数据在100STYLE数据集上实现风格化的速度可控运动。  接下来，我需要按照用户指定的格式【问题】【方法】，将问题和方法分别提炼出来。问题部分需要概括现有方法的不足，即稀少步态数据导致对齐问题、形态限制和风格退化。方法部分要突出两阶段框架，特别是相位对齐的步态模型和RL政策，以及跨形态和速度控制的能力。结论部分可能需要包括实验结果，但用户要求的是问题和方法，所以可能不需要结论，但用户给的示例中有结论，可能需要确认。不过用户提供的示例输出里只有问题和方法，所以可能用户希望只总结问题和方法，但根据用户提供的原始查询，用户给的示例输出是【问题】【方法】，总字数控制在300字以内，可能用户示例中的输出有误，需要仔细看用户的要求。  用户的要求是严格按照【问题】【方法】，总字数控制在300字以内，所以可能用户希望输出的是问题和方法，而结论可能不需要。但原论文摘要中的结论部分可能包含在方法中，比如实验结果。但根据用户提供的示例输出，比如之前的例子，|
|**2026-12-03**|**Fast-RUA: Post-Training a Real-Time Robot-Use Agent**|Yanjiang Guo et.al.|[2612.06021](http://arxiv.org/abs/2612.06021)|null|<think> 好的，我需要帮用户用中文精简总结这篇论文，严格按照【问题】【方法】，总字数控制在300字以内。首先，我得仔细阅读用户提供的论文摘要，抓住核心内容。  论文的问题是关于Robot-Use Agents（RUAs）的两大障碍：依赖前沿专有模型和高推理延迟。用户要求突出核心创新点，避免技术细节，所以我要把重点放在Fast-RUA的设计选择上。  接下来是方法部分。作者的两个关键设计选择：一是调用3D感知工具减少计算负担，二是通过SFT和RL训练让模型推理更简洁。需要简明扼要地表达这两点，同时提到在LIBERO和RoboLab上的表现，比如成功率提升。  结论部分需要总结成果，比如部署在开源模型、实时性提升、基准测试结果等。要注意字数限制，确保每部分不超过要求，并且所有内容在同一行，不换行，无其他解释。  现在检查格式是否正确，确保问题、方法、结论各部分用方括号括起，中间用竖线分隔，总字数是否符合。可能需要调整用词，比如“调用”换成“整合”更简洁。确认核心创新点是否突出，如工具调用和高效推理，以及实验结果中的百分比和效率提升。  最后，确保没有技术细节，比如具体的模型名称（如Qwen）可能不需要，用户摘要里提到的是SFT和RL，所以保留即可。确认所有内容在300字以内，结构正确，没有换行符，符合用户要求。 </think> [问题]Robot-Use Agents存在依赖专有模型和高推理延迟两大实践障碍[方法]Fast-RUA通过整合3D感知工具降低计算负担，结合SFT+RL训练实现高效推理，缩短 rollout 时间[结论]在LIBERO基准上30次RL迭代达88.76%且耗时10小时，RoboLab基准零样本成功率提升至50.8%，支持开源部署和实时执行|
|**2026-12-03**|**Efficient Online Robotic Reinforcement Learning with Explicit Manifold Alignment**|Wenkai Guo et.al.|[2612.05844](http://arxiv.org/abs/2612.05844)|null|<think> 好的，我现在需要帮用户总结这篇论文。首先，用户的要求很明确，要严格按照【问题】【方法】，总字数控制在300字以内，用中文，并且突出核心创新点，避免技术细节。用户还特别强调要直接输出总结内容，按照指定格式，同一行内，不要换行符和其他解释。  首先，我得仔细阅读论文的摘要。问题部分主要讲的是在线强化学习在机器人接触丰富操作中成功率低，因为稀疏的二进制奖励，传统方法依赖手工设计奖励函数，无法区分有信息和无效的失败尝试，导致探索效率低和奖励破解。方法部分，REMA通过显式流形对齐来优化信用分配，惩罚无效偏离，保留有效尝试。具体步骤是构建参考流形，使用成功轨迹的谱压缩，低频成分代表任务相关模式，在线评估失败轨迹的谱距离，偏离远的受惩罚。结论部分实验显示REMA在仿真和真实任务中表现更好，人机协作时干预减少，自主成功率提高。  接下来需要将问题、方法、结论分别提炼，确保不超过300字。要注意避免技术细节，比如谱压缩的具体步骤不需要提，但需要说明参考流形的构建和低频成分的作用。核心创新点在于显式流形对齐来区分有效和无效尝试，优化信用分配，减少干预，提高成功率。  然后检查格式是否符合要求，是否在同一行，没有换行符，是否严格按照【问题】【方法】【结论】的顺序。需要确保语言精简，信息准确，突出创新点。比如问题部分要简明指出传统方法的不足，方法部分强调显式流形对齐和谱距离评估，结论部分用数据支持效果。  最后，确认字数是否在限制内，可能需要多次调整措辞，比如将“通过显式流形对齐优化信用分配”简化为“显式流形对齐优化信用分配”，确保每个部分简洁有力。同时检查是否有冗余信息，比如项目网站链接不需要包含在内。确保所有内容连贯，符合用户的具体要求。 </think> 【问题】在线强化学习在接触丰富机器人操作中因稀疏奖励导致探索效率低，传统方法依赖手工设计奖励函数且无法区分有效失败与无效尝试，易引发探索 inefficiency 和 reward hacking【方法】提出显式流形对齐强化学习（REMA），通过|
|**2026-12-02**|**DexScale: A Disaggregated, Live-Editable Framework for Continual Robot Learning at Scale**|Sam Mady et.al.|[2612.04162](http://arxiv.org/abs/2612.04162)|null|<think> 好的，我现在需要处理用户的查询，帮他精简总结一篇论文。首先，我得仔细阅读用户的要求，确保完全理解。用户希望用中文，严格按照【问题】【方法】，总字数控制在300字以内，并且要突出核心创新点，避免技术细节。输出格式必须严格按照指定，所有内容在同一行，不要换行和其他解释。  首先，我需要解析论文的问题和方法部分。论文标题是DexScale，主要解决的是大规模强化学习训练中的问题。摘要里提到传统方法将仿真、数据存储和政策优化紧密耦合，导致训练脆弱且僵化，比如单点故障导致整个训练中断，环境需要预先设计，课程固定，错误纠正需要重启。问题部分应该总结这些痛点，比如训练耦合、脆弱性、僵化性、无法动态调整。  接下来是方法部分。DexScale的核心创新是将训练拆分为模拟器、GPU缓冲区和学习者，允许独立更新和扩展，同时LLM代理实时监控和调整任务、数据源和计算资源。需要突出离散化组件、LLM动态调整、弹性协同训练这几个点。结论部分要说明DexScale解决了问题，提升了灵活性和扩展性，并开源了框架和LLM指导。  然后要检查是否符合格式要求，确保问题、方法、结论各部分用方括号括起，中间用空格分隔，总字数不超过300。需要注意避免技术细节，比如具体的组件名称可能不需要详细说明，而是用更概括的语言。同时要确保所有内容在同一行，没有换行符，比如用空格分隔而不是换行。  可能遇到的难点是如何在有限的字数内准确传达核心创新点。需要反复精简语言，例如将“将RL训练从固定任务转化为持续、可编辑的过程”简化为“将RL训练转为持续可编辑流程”。同时要确保每个部分的信息完整，不遗漏关键点。  最后，检查输出是否符合用户的所有要求，特别是格式和字数限制。确保没有使用任何Markdown，纯文本，严格按照示例格式。可能还需要多次调整措辞，确保信息准确且简洁。 </think> 【问题】大规模强化学习训练存在耦合脆弱、僵化难调、错误重启成本高、环境依赖固定等痛点；【方法】DexScale通过解耦仿真-数据存储-优化组件实现弹性扩展，引入LLM实时动态调整任务、数据源与计算资源|
|**2026-12-01**|**Can Policy Structure Compensate for Simplified Training Environments in Autonomous Driving?**|Simon Idoko et.al.|[2612.02001](http://arxiv.org/abs/2612.02001)|null|<think> 好的，我需要帮用户精简总结这篇论文，按照指定的格式：问题、方法、结论，总字数控制在300字以内。首先，我得仔细阅读用户提供的论文摘要，抓住核心内容。  论文的问题是关于自动驾驶政策结构是否能弥补简化训练环境带来的不足，并支持向复杂条件迁移。方法部分提到了使用LCEM和轻量级模拟器训练，结合模仿学习和强化学习，利用即时传感器数据，直接迁移到CARLA环境。结论显示迁移后的政策在多个基准测试中表现优异，尤其在自定义场景中效果显著，但仍有提升空间，特别是通过预处理参考路线。  用户要求突出核心创新点，避免技术细节。我需要确保问题、方法和结论各部分简洁明了，不包含冗余信息。同时要注意格式严格，同一行内，无换行符，不添加解释。  检查字数，确保不超过300字。可能需要调整用词，比如将“develop a learned variant of the cross-entropy method (LCEM)”简化为“提出基于改进交叉熵法的轨迹优化器”。确认所有关键点都涵盖：问题、方法、结论，以及创新点如LCEM、轻量训练、直接迁移、参考路线预处理的影响。  最后，严格按照格式输出，确保没有换行或额外内容。再通读一遍，确认符合用户的所有要求。 </think> 问题：自动驾驶政策能否弥补简化训练环境并支持复杂场景迁移；方法：提出基于改进交叉熵法的轨迹优化器，在轻量级直线道路模拟器中结合模仿与强化学习训练，利用即时位置/速度/车道数据直接迁移至CARLA；结论：迁移后政策在Longest6 v2基准得分61（98%路线完成），自定义场景显著优于基线，预处理参考路线可使得分达68（98%），但仍有5分差距。|
|**2026-11-30**|**RoboPSer: Reliable and Diverse Robotic Pen Spinning via Guided Model-to-Policy Refinement**|Xueyi Liu et.al.|[2611.41908](http://arxiv.org/abs/2611.41908)|null|<think> 好的，用户让我总结这篇论文，要求严格按照问题、方法、结论的格式，控制在300字以内，突出核心创新点，避免技术细节。首先，我需要仔细阅读论文摘要，找出关键点。  问题部分应该说明传统模拟训练的 policies 在真实机器人上失败的原因，特别是需要精确力控制和接触转换的任务。方法部分要涵盖他们提出的三个阶段框架，包括如何利用真实世界经验改进训练模拟器和控制器，以及物理试验和混合仿真器的作用。结论要强调成功率提升到98%以上，以及政策泛化能力。  用户特别强调要精简，所以需要去掉技术细节，比如具体的任务数量或百分比，但关键数据如98%和100%的成功率必须保留。同时要确保所有内容在同一行，不换行，没有其他解释。需要检查是否符合格式，有没有遗漏核心创新点，比如混合仿真器和直接现实优化。最后确认字数是否在限制内。 </think> 问题：传统模拟训练的机械臂 policies 在真实机器人执行接触敏感的精细操作（如转笔）时因力控制与接触转换精度不足导致完全失败；直接转移策略难以适应动态摩擦和几何约束；现有方法缺乏闭环优化与跨任务泛化能力。方法：提出三阶段框架（物理试验-混合仿真补偿-现实强化学习），通过物理 trials 建立初始成功轨迹，开发共享接触补偿的混合仿真器解决接触模型失配，利用现实 rollouts 直接优化政策并学习协调残差序列。结论：六动态四静态任务中98%成功率（九项96%+，六项100%），最长持续转30分钟，250-500轮现实优化后96-100%跨对象泛化，验证了闭环模拟-现实协同优化路径。|
|**2026-11-30**|**Harness $^2$ : Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation**|Zekai Li et.al.|[2611.41846](http://arxiv.org/abs/2611.41846)|null|<think> 嗯，用户让我用中文精简总结这篇论文，严格按照问题、方法、结论的格式，控制在300字以内。首先，我需要仔细阅读论文的摘要，找出核心内容。  问题部分应该指出当前VLM在精细操作中的不足，比如毫米级对齐和稳定接触的问题，以及现有方法依赖人工工程的问题。方法部分要突出Harness²的创新点，比如自动构建机器人 harness，通过训练视觉定位和动作技能，利用强化学习专家数据，无需真实演示。结论要说明在仿真和真实机器人上的性能提升，特别是成功率从38.5%到69.0%，超过传统方法。  用户强调要突出核心创新点，避免技术细节，所以不能深入讲解训练过程或具体算法。需要确保格式正确，所有内容在同一行，无换行符，严格按照问题、方法、结论排列。还要注意字数限制，可能需要多次精简，比如用更简洁的词汇替换长句，比如“通过自动构建”代替“提出Harness²，其中编码代理接管工程”，确保每个部分的信息准确且简洁。  检查是否有遗漏的关键数据，比如任务数量、成功率对比，以及真实机器人上的成果。确认所有信息准确无误，没有技术术语，符合用户的要求。最后，确保输出格式正确，没有多余的解释或格式错误。 </think> 问题：视觉语言模型（VLM）在精细操作（毫米级对齐与稳定接触）中依赖人工工程且成功率低；方法：Harness²自动构建机器人 harness，通过训练分阶段视觉定位与动作技能（基于强化学习专家数据），无需真实演示；结论：在8项RoboDojo任务中成功率从38.5%提升至69.0%，实机测试超越需100次真实演示的VLA。|
|**2026-11-30**|**Checkerboard No More: Camera Self-Calibration from Robot Kinematics**|Yingjia Zhang et.al.|[2611.41721](http://arxiv.org/abs/2611.41721)|null|<think> 好的，我现在需要处理用户的请求，帮他精简总结一篇论文。首先，我得仔细阅读用户提供的资料，确保完全理解要求。用户给的论文标题是“Checkerboard No More: Camera Self-Calibration from Robot Kinematics”，摘要里提到他们提出了一种新的方法叫HECK，不需要手动 checkerboard，而是用深度图像、关节配置和机器人模型来自动校准。  用户的要求很明确：用中文精简总结，严格按照【问题】【方法】，总字数控制在300字以内，突出核心创新点，避免技术细节，直接输出格式，同一行内，不要换行，不要其他解释。同时用户强调严格按照指定格式，所以必须注意结构。  首先，我需要确定问题的核心。原问题应该是传统的机器人自标定依赖手动 checkerboard，无法处理记录数据，存在局限性。然后方法部分，HECK的关键创新点在于利用深度图像、关节配置和机器人模型，通过渲染模型并与观测深度对比，用强化学习选择有价值的配置，不需要真实训练数据，效果显著提升。  接下来要确保语言简洁，避免技术细节。比如，不需要详细说明网络训练在仿真中进行，或者具体误差数据，但用户给的摘要中提到误差和AUC提升，可能需要简要提及结果作为方法的优势。  然后检查字数，用户要求300字以内，但实际总结可能更短。需要确保问题和方法部分各一段，结论可能用户没有要求，但根据示例可能有结论部分？不过用户给的示例输出只有【问题】【方法】，可能用户可能误写，但根据用户提供的模板，应该是【问题】【方法】【结论】，但用户给的例子中输出只有【问题】【方法】，可能用户有误。需要再仔细看用户的要求。  用户提供的示例输出是：  【问题】传统机器人自标定依赖手动棋盘格，无法处理记录数据且存在误差；【方法】HECK通过渲染机器人模型与深度图像对比，强化学习选择有效配置，无需真实数据；【结论】误差低于2cm，AUC提升8-29点，效果优于传统方法。  但用户当前的问题描述中，用户给的论文摘要里没有明确结论部分，但用户要求严格按照【问题】【方法】，总字数控制在300字以内，但示例中却包含了结论。这可能存在矛盾。需要仔细看用户的具体指示。  用户现在的查询中，论文摘要部分没有结论，但用户要求的总结格式|
|**2026-11-25**|**Nav4Manip: From Navigation to Dexterous Mobile Manipulation through Co-Evolution**|Yusen Feng et.al.|[2611.34655](http://arxiv.org/abs/2611.34655)|null|
|**2026-11-24**|**At the Limit: Autonomous Vehicle Drifting under Generative Policies**|Jie He et.al.|[2611.33040](http://arxiv.org/abs/2611.33040)|null|
|**2026-11-23**|**RoboUniverse-10K: Toward the Scaling Era of Agentic Robotics via Real-to-Sim Environments**|Jinkun Liu et.al.|[2611.31002](http://arxiv.org/abs/2611.31002)|null|
|**2026-11-23**|**Generalizing Agentic Robotics via Multi-Teacher On-Policy Distillation**|Xinxin Liu et.al.|[2611.30997](http://arxiv.org/abs/2611.30997)|null|
|**2026-11-23**|**Beyond Domain Randomization: Real-World Policy Adaptation in Learned Dynamics for Legged Robots**|Rui Dai et.al.|[2611.30784](http://arxiv.org/abs/2611.30784)|null|
|**2026-11-19**|**Exposure-Aware Informative Path Planning Using Deep Reinforcement Learning**|Muzaffar Qureshi et.al.|[2611.26302](http://arxiv.org/abs/2611.26302)|null|
|**2026-11-19**|**EmbodyAgent: Post-Training Embodied VLM Agents via Distillation, SFT, and RL**|Wei Dai et.al.|[2611.26196](http://arxiv.org/abs/2611.26196)|null|
|**2026-11-16**|**Competent Autonomous Driving Through Fine Tuning Vision Language Action Models with Symbolic Traffic Rules**|Barkin Dagda et.al.|[2611.20648](http://arxiv.org/abs/2611.20648)|null|
|**2026-11-16**|**Fuzzy Explainable Continual Hierarchical Reinforcement Learning for Robotic Navigation**|Peng Qin et.al.|[2611.20427](http://arxiv.org/abs/2611.20427)|null|
|**2026-11-15**|**Cleanly-DINO: Efficiently Learning Visual Task Spaces for Robotics**|Adrian Röfer et.al.|[2611.20137](http://arxiv.org/abs/2611.20137)|null|
|**2026-11-05**|**Latent RL Priors for Data-Efficient Dexterous Manipulation**|Yixiao Wang et.al.|[2611.08458](http://arxiv.org/abs/2611.08458)|null|
|**2026-11-05**|**Reinforcing End-to-End Autonomous Driving Safety via Negative-Aware Planning in a Unified World-Action Model**|Zihao Zhang et.al.|[2611.08111](http://arxiv.org/abs/2611.08111)|null|
|**2026-11-05**|**TactileLab: Sim-to-Real Dexterous Robot Manipulation with Efficient Shear-Sensitive Tactile Simulation**|Yijiong Lin et.al.|[2611.07881](http://arxiv.org/abs/2611.07881)|null|
|**2026-11-04**|**Reinforcement Learning Enables Scaling Generalist Robot Policy Improvement**|Michal Korniak et.al.|[2611.06905](http://arxiv.org/abs/2611.06905)|null|
|**2026-11-04**|**Dynamic Shape Control of Soft Trunk Robots**|Hehui Zheng et.al.|[2611.06625](http://arxiv.org/abs/2611.06625)|null|
|**2026-11-04**|**H^2MARL: Hierarchical Heterogeneous Multi-agent Reinforcement Learning for Humanoid Robot Control**|Xuemin Hu et.al.|[2611.06523](http://arxiv.org/abs/2611.06523)|null|
|**2026-11-04**|**TwinBridge: Digital Twin-Driven Policy and Reward Transfer for Real-World Reinforcement Learning in Laboratory Robotics**|Shu'ang Sun et.al.|[2611.06442](http://arxiv.org/abs/2611.06442)|null|
|**2026-11-03**|**WayTrace: A Map-to-Language-to-Trace Hierarchy for Embodied Urban Navigation**|Manthan Patel et.al.|[2611.05129](http://arxiv.org/abs/2611.05129)|null|
|**2026-11-03**|**CRONOS: Benchmarking Non-Episodic Reinforcement Learning for Robotic Manipulation**|Po-Yi Wu et.al.|[2611.05080](http://arxiv.org/abs/2611.05080)|null|
|**2026-11-03**|**LLMs as MDP Designers: A Dependency-Aware Agentic Framework for Automated Robot Policy Generation**|Hong Je-Gal et.al.|[2611.04974](http://arxiv.org/abs/2611.04974)|null|
|**2026-11-02**|**BeyondContact: A Reinforcement Learning Framework for Airflow-Based Non-Contact Manipulation**|Peiyu Yang et.al.|[2611.03059](http://arxiv.org/abs/2611.03059)|null|
|**2026-10-29**|**MUSBRIC: LEGO-Compatible Pneumatic Muscle Bricks for Reconfigurable Musculoskeletal Robots**|Qiyao Wang et.al.|[2610.40285](http://arxiv.org/abs/2610.40285)|null|
|**2026-10-29**|**Event2Reward: Learning Robotic Rewards from Progress Relations**|Junnan Nie et.al.|[2610.39212](http://arxiv.org/abs/2610.39212)|null|
|**2026-10-28**|**Robotic Data Inoculation**|Qiyang Li et.al.|[2610.39054](http://arxiv.org/abs/2610.39054)|null|
|**2026-10-15**|**Value as Memory: Online Value-Guided Post-training for General Robot Policies**|Wenye Yu et.al.|[2610.22368](http://arxiv.org/abs/2610.22368)|null|
|**2026-10-15**|**Sim-to-Real Reinforcement Learning for Path-Safe Target Reaching in Robotic Harvesting of Hydroponic Lettuce**|Al Bashir et.al.|[2610.22337](http://arxiv.org/abs/2610.22337)|null|
|**2026-10-07**|**HuMBLE: Human Motion-Driven Behavior Learning for Embodied Locomotion**|Mike Zhang et.al.|[2610.10489](http://arxiv.org/abs/2610.10489)|null|
|**2026-10-07**|**Decoding Neural Population Dynamics through Robotic Analog**|Wenhui Chen et.al.|[2610.09977](http://arxiv.org/abs/2610.09977)|null|
|**2026-09-25**|**See to Reach, Feel to Grasp: Learning A Blind Grasp Reflex for Anthropomorphic Robotic Hands**|Alexander Alexiev et.al.|[2609.31323](http://arxiv.org/abs/2609.31323)|null|
|**2026-09-24**|**Temporal Gradient Inversion for Private Trajectory Reconstruction in Embodied Reinforcement Learning**|Sudip Bhujel et.al.|[2609.30258](http://arxiv.org/abs/2609.30258)|null|
|**2026-09-24**|**Res-HIL: Human-Guided Residual Reinforcement Learning for Sample-Efficient Dexterous Manipulation**|Mariia Iavorskaia et.al.|[2609.30023](http://arxiv.org/abs/2609.30023)|null|
|**2026-09-22**|**ForeDrive: Foresight-Guided End-to-End Autonomous Driving with a Planning-Relevant Latent World Model**|Sinuo Wang et.al.|[2609.26299](http://arxiv.org/abs/2609.26299)|null|
|**2026-09-18**|**From Pretraining to Proficiency: Real-World Subtask RL for Long-Horizon Manipulation with Minimal Human Intervention**|Sichang Su et.al.|[2609.21788](http://arxiv.org/abs/2609.21788)|null|
|**2026-09-18**|**Potential-Field Action Representation for Reinforcement Learning in Contact-Rich Manipulation**|Xinyu Liu et.al.|[2609.21609](http://arxiv.org/abs/2609.21609)|null|
|**2026-09-17**|**MILER: Semantic Mid-Level Representation for Sim-to-Real Reinforcement Learning in Unstructured Autonomous Driving**|Thomas Steinecker et.al.|[2609.20747](http://arxiv.org/abs/2609.20747)|null|
|**2026-09-17**|**Learning Slope-Adaptive Whole-Body Locomotion for Humanoid Robots in Roofing Construction**|Songyang Liu et.al.|[2609.20558](http://arxiv.org/abs/2609.20558)|null|
|**2026-09-17**|**Visual Sim-to-Real Learning for Robotic Insertion under Geometric Variations: Application to Rebar Installation**|Tao Sun et.al.|[2609.20477](http://arxiv.org/abs/2609.20477)|null|
|**2026-09-17**|**A Mathematical Model of Motivated Emotional Mind - Cognitive Embodied System**|Wiesław L. Galus et.al.|[2609.20437](http://arxiv.org/abs/2609.20437)|null|
|**2026-09-17**|**AnyViewDex: View-Invariant Dexterous Manipulation from RGB Observations**|Soham Patil et.al.|[2609.20107](http://arxiv.org/abs/2609.20107)|null|
|**2026-09-16**|**Learning Holistic Whole-Body Loco-Manipulation with a Bipedal Mobile Manipulator**|Zhongyu Chen et.al.|[2609.18930](http://arxiv.org/abs/2609.18930)|null|
|**2026-09-16**|**KINO: A Keyframe Interface for VLM Planning and Whole-Body Control in Humanoid Loco-Manipulation**|Sitong Chen et.al.|[2609.18869](http://arxiv.org/abs/2609.18869)|null|
|**2026-09-16**|**M $^3$ P-R1: Reinforcement Learning for Large Language Model Guided Multi-Modal Motion Planning via MIP Code Generation**|Xingpeng Sun et.al.|[2609.18669](http://arxiv.org/abs/2609.18669)|null|
|**2026-09-16**|**FIERCE: From Generalist Robot Policies to Fast Specialists via Progress-Failure Feedback**|Runjia Tan et.al.|[2609.18651](http://arxiv.org/abs/2609.18651)|null|
|**2026-09-15**|**FluxVLA Engine: A One-Stop VLA Engineering Platform for Embodied Intelligence**|Yinhao Li et.al.|[2609.17210](http://arxiv.org/abs/2609.17210)|null|
|**2026-09-15**|**Fingers as Legs: Learning Self-Supported Locomotion and Manipulation with an Anthropomorphic Hand**|Amirhossein Kazemipour et.al.|[2609.17172](http://arxiv.org/abs/2609.17172)|null|
|**2026-09-09**|**HaWMPO: Hallucination-Aware World Model-based Policy Optimization for Generalist Robot Policy**|Zengjue Chen et.al.|[2609.09941](http://arxiv.org/abs/2609.09941)|null|
|**2026-09-04**|**Human-Human & Human-Robot Interaction Transformer (H2INT) for Robot Navigation in Dense and Uncertain Crowds**|Ao Shen et.al.|[2609.05300](http://arxiv.org/abs/2609.05300)|null|
|**2026-09-04**|**Morphology and actuation as inductive biases in robotic hand manipulation**|Zalán Tari et.al.|[2609.05206](http://arxiv.org/abs/2609.05206)|null|
|**2026-08-27**|**Diffusion Policies for Short-Horizon Planning in Robot Crowd Navigation**|Wendong Li et.al.|[2608.27158](http://arxiv.org/abs/2608.27158)|null|
|**2026-08-27**|**GRAFT: Grounded and Efficient Online Reinforcement Adaptation for Fine-Grained Robot Manipulation**|Yibo Qiu et.al.|[2608.27079](http://arxiv.org/abs/2608.27079)|null|
|**2026-08-26**|**$R^3$ : Training Robots to Reason in Natural Language via Reinforcement Learning**|Lehong Wu et.al.|[2608.26053](http://arxiv.org/abs/2608.26053)|null|
|**2026-08-24**|**Reward-Free Continual Adaptation for Resilient Space Robots**|Andrej Orsula et.al.|[2608.23452](http://arxiv.org/abs/2608.23452)|null|
|**2026-08-24**|**Distributed Trajectory Planning and Resource Allocation for Dynamic Multi-UAV Collaborative Computing**|Tiankui Zhang et.al.|[2608.23123](http://arxiv.org/abs/2608.23123)|null|
|**2026-08-21**|**Beyond Imitation: Self-Improving Robot Policies via Off-Policy Q-Planning**|Varun Giridhar et.al.|[2608.21204](http://arxiv.org/abs/2608.21204)|null|
|**2026-08-21**|**Teaching is a Process: The TOSS Framework for Modeling Human Teaching Decisions in Human-Interactive Robot Learning**|Bernhard Hilpert et.al.|[2608.21083](http://arxiv.org/abs/2608.21083)|null|
|**2026-08-20**|**RoMAN-Flow: Taming Autoregressive Normalizing Flows for Offline Reinforcement Learning in Robotic Manipulation**|Shaoxuan Wang et.al.|[2608.20208](http://arxiv.org/abs/2608.20208)|null|
|**2026-08-20**|**Multi-Agent Orchestration with the Common-Sense Reasoning Capabilities of LLMs for Autonomous Driving**|Mehdi Azarafza et.al.|[2608.20129](http://arxiv.org/abs/2608.20129)|null|
|**2026-08-18**|**tinyDSM: A Framework for Skill Modeling and Development for Resource-Constrained Millirobots**|Markus D. Kobelrausch et.al.|[2608.17596](http://arxiv.org/abs/2608.17596)|null|
|**2026-08-18**|**Embodied-Navigator: Point, Think, Memorize, and Align for Efficient Navigation**|Hongyan Feng et.al.|[2608.17512](http://arxiv.org/abs/2608.17512)|null|
|**2026-08-17**|**HAF: Adapting Generalist VLAs to Humanoid Whole-Body Loco-manipulation via Hierarchical Action Flow and Spectral Latent RL**|Langzhe Gu et.al.|[2608.16837](http://arxiv.org/abs/2608.16837)|null|
|**2026-08-17**|**The Ethical Decision Head: Operationalizing Normative Ethics in Autonomous Vehicles via Reinforcement Learning from Human Feedback**|Thomas Mbrice et.al.|[2608.16710](http://arxiv.org/abs/2608.16710)|null|
|**2026-08-13**|**FIRE-VLA: Failure-Informed Self-Evolution for Vision-Language-Action Models in Autonomous Driving**|Hao Dou et.al.|[2608.13395](http://arxiv.org/abs/2608.13395)|null|
|**2026-08-06**|**Beyond Flat Policies: Hierarchical Post-Training for Embodied Agents in Robotic Manipulation**|He Kong et.al.|[2608.05999](http://arxiv.org/abs/2608.05999)|null|
|**2026-08-04**|**GORDON: Graph-based Object-centric Rewards for Decomposition of Long-Horizon Manipulation**|Andrea Protopapa et.al.|[2608.03753](http://arxiv.org/abs/2608.03753)|null|
|**2026-08-02**|**RL Bootstrapping of OpenVLA-OFT for a Novel Robot Embodiment**|Damir Nurtdinov et.al.|[2608.01013](http://arxiv.org/abs/2608.01013)|null|
|**2026-08-01**|**Minute-Scale Training for Microrobot Navigation**|Yinghan Sun et.al.|[2608.00854](http://arxiv.org/abs/2608.00854)|null|
|**2026-07-31**|**CLIFT: Turning Gemini Robotics On-Device into Humanoid Specialists via Non-Invasive Closed-Loop Iterative Fine-Tuning**|Yuxin Chen et.al.|[2607.29172](http://arxiv.org/abs/2607.29172)|null|
|**2026-07-30**|**MARS-RA: Rank Aggregation for Credit Assignment via Multimodal Comparisons in Embodied Multi-Agent Cooperation**|Dawei Wang et.al.|[2607.27967](http://arxiv.org/abs/2607.27967)|null|
|**2026-07-30**|**Learning Social Robot Navigation By Sensing Human Legs**|Alberto Vaglio et.al.|[2607.27922](http://arxiv.org/abs/2607.27922)|null|
|**2026-07-29**|**SymmGrid: Super-Scaling On-Robot Learning with Parallelized Symmetries and Egocentric-Exocentric Visual Perception**|Gabe Everett et.al.|[2607.26985](http://arxiv.org/abs/2607.26985)|null|
|**2026-07-29**|**RLMM-Flow: A Flow-based Mobile Manipulation Framework with Latent-Space Reinforcement Learning**|Shuhang Wang et.al.|[2607.26460](http://arxiv.org/abs/2607.26460)|null|
|**2026-07-23**|**Compact Latent Coordination for Autonomous Vehicles at Unsignalized Intersections**|Gil Lifshits et.al.|[2607.21488](http://arxiv.org/abs/2607.21488)|null|
|**2026-07-22**|**Towards Miniature Humanoid Tele-Loco-Manipulation Using Virtual Reality and Reinforcement Learning**|Nicolas Kosanovic et.al.|[2607.20399](http://arxiv.org/abs/2607.20399)|null|
|**2026-07-20**|**Importance Sampling and PCA for Finding Failures in Commercial Autonomous Vehicles**|Hailey Warner et.al.|[2607.18106](http://arxiv.org/abs/2607.18106)|null|
|**2026-07-17**|**Data and Learning Where it Matters for Contact-Rich Manipulation**|Oliver Hausdörfer et.al.|[2607.15982](http://arxiv.org/abs/2607.15982)|null|
|**2026-07-16**|**WorkDrive: Roadwork Chain of Causation for Autonomous Driving**|Tianyi Jiang et.al.|[2607.14727](http://arxiv.org/abs/2607.14727)|null|
|**2026-07-13**|**Robust In-Hand Manipulation via Priors in Reinforcement Learning and Mechanical Design**|Yifei Chen et.al.|[2607.12105](http://arxiv.org/abs/2607.12105)|null|
|**2026-07-13**|**A Minimalist Retargeting-Guided Reinforcement Learning Recipe for Dexterous Manipulation**|Yunhai Feng et.al.|[2607.11874](http://arxiv.org/abs/2607.11874)|null|
|**2026-07-10**|**Shortcut Trajectory Planning for Efficient Offline Reinforcement Learning**|Guanquan Wang et.al.|[2607.09336](http://arxiv.org/abs/2607.09336)|null|
|**2026-07-07**|**LAMP: Latent Motion Prior-Guided Real-World Learning for Dexterous Hand Manipulation**|Xinye Yang et.al.|[2607.06323](http://arxiv.org/abs/2607.06323)|null|
|**2026-07-07**|**Can Reinforcement Learning Efficiently Discover Price Manipulation?**|Ioanna-Yvonni Tsaknaki et.al.|[2607.06121](http://arxiv.org/abs/2607.06121)|null|
|**2026-07-06**|**Do Vision-Language-Action Models Mean What They Say? On the Role of Faithfulness in Embodied Reasoning**|Matthew Foutter et.al.|[2607.04681](http://arxiv.org/abs/2607.04681)|null|
|**2026-07-06**|**PixelPilot: Scalable Vision-Language-Action Models for End-to-End Autonomous Driving**|Pin Tang et.al.|[2607.04637](http://arxiv.org/abs/2607.04637)|null|
|**2026-07-05**|**A Perception-Manipulation Robotics System for Food Cutting**|Xinyuan Luo et.al.|[2607.04367](http://arxiv.org/abs/2607.04367)|null|
|**2026-07-02**|**EAGLE-360: Embodied Active Global-to-Local Exploration in 360 $^\circ$**|Jingtao Xu et.al.|[2607.02479](http://arxiv.org/abs/2607.02479)|null|
|**2026-07-02**|**WorldSample: Closed-loop Real-robot RL with World Modelling**|Yuquan Xue et.al.|[2607.02431](http://arxiv.org/abs/2607.02431)|null|
|**2026-07-02**|**Actuator Reality Shaping for Zero-Shot Sim-to-Real Robot Learning**|Satoshi Yamamori et.al.|[2607.02205](http://arxiv.org/abs/2607.02205)|null|
|**2026-06-30**|**OopsieVerse: A Safety Benchmark with Damage-Aware Simulation for Robot Manipulation**|Arnav Balaji et.al.|[2606.31993](http://arxiv.org/abs/2606.31993)|null|
|**2026-06-30**|**Adapting Generalist Robot Policies with Semantic Reinforcement Learning**|Jagdeep Singh Bhatia et.al.|[2606.31958](http://arxiv.org/abs/2606.31958)|null|
|**2026-06-30**|**CoDex: Learning Compositional Dexterous Functional Manipulation without Demonstrations**|Bowen Jiang et.al.|[2606.31909](http://arxiv.org/abs/2606.31909)|null|
|**2026-06-30**|**Reinforcement Learning-Based Control for an Inline Skating Humanoid Robot**|Ethan Marot et.al.|[2606.31807](http://arxiv.org/abs/2606.31807)|null|
|**2026-06-26**|**Learning Stable In-Grasp Manipulation in a Non-Dropping Action Space**|Ha Thang Long Doan et.al.|[2606.28196](http://arxiv.org/abs/2606.28196)|null|
|**2026-06-26**|**PhysisForcing: Physics Reinforced World Simulator for Robotic Manipulation**|Peiwen Zhang et.al.|[2606.28128](http://arxiv.org/abs/2606.28128)|null|
|**2026-06-26**|**PPO-EAL: Exact Augmented Lagrangian Proximal Policy Optimization for Safe Robotic Control**|Jiatao Ding et.al.|[2606.27861](http://arxiv.org/abs/2606.27861)|null|
|**2026-06-25**|**VibeAct: Vibration to Actions for Contact-Rich Reactive Robot Dexterity**|Yuemin Mao et.al.|[2606.27344](http://arxiv.org/abs/2606.27344)|null|
|**2026-06-25**|**RobOralScan: Learning Active Intraoral Scanning for Robotic Dental Reconstruction**|Jinhyung Lee et.al.|[2606.26955](http://arxiv.org/abs/2606.26955)|null|
|**2026-06-24**|**Deep Reinforcement Learning-Enhanced Event-Triggered Data-Driven Predictive Control for a 3D Cable-Driven Soft Robotic Arm**|Cheng Ouyang et.al.|[2606.26048](http://arxiv.org/abs/2606.26048)|null|
|**2026-06-24**|**Learning Robot Visual Navigation in Crowds via Intention-Aware Scene Representations**|Han Bao et.al.|[2606.26047](http://arxiv.org/abs/2606.26047)|null|
|**2026-06-24**|**StairMaster: Learning to Conquer Risky Hollow Stairs for Agile Quadrupedal Robots**|Xincheng Tang et.al.|[2606.25765](http://arxiv.org/abs/2606.25765)|null|
|**2026-06-23**|**NoContactNoWorries: Estimating Contact through Vision and Proprioception for In-Hand Dexterous Manipulation**|Soham Patil et.al.|[2606.24450](http://arxiv.org/abs/2606.24450)|null|
|**2026-06-21**|**Scalable Multi-Task Data Generation via Reinforcement Learning for Language-Conditioned Bimanual Dexterous Manipulation**|Zechu Li et.al.|[2606.22471](http://arxiv.org/abs/2606.22471)|null|
|**2026-06-21**|**FlowDPG: Deterministic Policy Gradient on Flow Matching Policies for Real-World Manipulation**|Kexin Shi et.al.|[2606.22303](http://arxiv.org/abs/2606.22303)|null|
|**2026-06-18**|**Generating Robot Hands from Human Demonstrations**|Sha Yi et.al.|[2606.20549](http://arxiv.org/abs/2606.20549)|null|
|**2026-06-18**|**A Neuromorphic Reinforcement Learning Framework for Efficient Pathfinding in Robotic Mobile Fulfillment Systems**|Junzhe Xu et.al.|[2606.20031](http://arxiv.org/abs/2606.20031)|null|
|**2026-06-16**|**WireCraft: A Simulation Benchmark for Industrial DLO Manipulation**|Chongyu Zhu et.al.|[2606.18097](http://arxiv.org/abs/2606.18097)|null|
|**2026-06-15**|**VENOM: Versatile Embodied Network for Omni-bodied Motion tracking**|Siddharth Padmanabhan et.al.|[2606.16696](http://arxiv.org/abs/2606.16696)|null|
|**2026-06-15**|**Reinforcement Learning with Inner-loop Dynamics Estimator for Aerial Manipulation under Uncertainty**|Shivansh Pratap Singh et.al.|[2606.16621](http://arxiv.org/abs/2606.16621)|null|
|**2026-06-12**|**AgentSpec: Understanding Embodied Agent Scaffolds Through Controlled Composition**|Jixuan Chen et.al.|[2606.14674](http://arxiv.org/abs/2606.14674)|null|
|**2026-06-12**|**Kine2Go: Kinematic dataset for the Unitree Go2 robot with diverse gaits and motions**|Władysław Pałucki et.al.|[2606.14433](http://arxiv.org/abs/2606.14433)|null|
|**2026-06-12**|**Robust Fall Recovery for Armless Bipedal-Wheeled Robots Via Force-Guided Learning**|Haidong Hou et.al.|[2606.14270](http://arxiv.org/abs/2606.14270)|null|
|**2026-06-11**|**Mana: Dexterous Manipulation of Articulated Tools**|Zhao-Heng Yin et.al.|[2606.13677](http://arxiv.org/abs/2606.13677)|null|
|**2026-06-11**|**Improving Robotic Generalist Policies via Flow Reversal Steering**|Andy Tang et.al.|[2606.13675](http://arxiv.org/abs/2606.13675)|null|
|**2026-06-10**|**DrivingAgent: Design and Scheduling Agents for Autonomous Driving Systems**|Zhongyu Xia et.al.|[2606.12236](http://arxiv.org/abs/2606.12236)|null|
|**2026-06-05**|**Rapid co-design of Buoyancy-assisted robots for Challenging Locomotion using Gaussian Evolutionary Specialists**|Ankit Sinha et.al.|[2606.07424](http://arxiv.org/abs/2606.07424)|null|
|**2026-06-04**|**MotionDisco: Motion Discovery for Extreme Humanoid Loco-Manipulation**|Ilyass Taouil et.al.|[2606.06139](http://arxiv.org/abs/2606.06139)|null|
|**2026-06-04**|**L-SDPPO: Policy Optimization of Spiking Diffusion Policy for Intra-vehicular Robotic Manipulation**|Liwen Zhang et.al.|[2606.06049](http://arxiv.org/abs/2606.06049)|null|
|**2026-05-29**|**Batched Differentiable Rigid Body Dynamics in PyTorch for GPU-Accelerated Robot Learning**|Yue Wang et.al.|[2605.31481](http://arxiv.org/abs/2605.31481)|null|
|**2026-05-27**|**Beyond Binary: Sim-to-Real Dexterous Manipulation with Physics-Grounded Contact Representation**|Jiahe Pan et.al.|[2605.28812](http://arxiv.org/abs/2605.28812)|null|
|**2026-05-27**|**SARAD: LLM-Based Safety-Aware Hybrid Reinforcement Learning with Collision Prediction for Autonomous Driving**|Kangyu Wu et.al.|[2605.28583](http://arxiv.org/abs/2605.28583)|null|
|**2026-05-22**|**Robotic Strawberry Harvesting with Robust Vision and Deep Reinforcement Learning based Sim-to-Real Control**|Al Bashir et.al.|[2605.23863](http://arxiv.org/abs/2605.23863)|null|
|**2026-05-20**|**roto 2.0: The Robot Tactile Olympiad**|Elle Miller et.al.|[2605.21429](http://arxiv.org/abs/2605.21429)|null|
|**2026-05-20**|**Learning Robust Dexterous In-Hand Manipulation from Joint Sensors with Proprioceptive Transformer**|Senlan Yao et.al.|[2605.21330](http://arxiv.org/abs/2605.21330)|null|
|**2026-05-19**|**RoHIL: Robust Human-in-the-Loop Robotic Reinforcement Learning Against Illumination Variations**|Shuoqin Zhang et.al.|[2605.19924](http://arxiv.org/abs/2605.19924)|null|
|**2026-05-19**|**Beyond Action Residuals: Real-World Robot Policy Steering via Bottleneck Latent Reinforcement Learning**|Dongjie Yu et.al.|[2605.19919](http://arxiv.org/abs/2605.19919)|null|
|**2026-05-13**|**RoboEvolve: Co-Evolving Planner-Simulator for Robotic Manipulation with Limited Data**|Harold Haodong Chen et.al.|[2605.13775](http://arxiv.org/abs/2605.13775)|null|
|**2026-05-13**|**Robot Squid Game: Quadrupedal Locomotion for Traversing Narrow Tunnels**|Amir Hossain Raj et.al.|[2605.13665](http://arxiv.org/abs/2605.13665)|null|
|**2026-05-11**|**Plan in Sandbox, Navigate in Open Worlds: Learning Physics-Grounded Abstracted Experience for Embodied Navigation**|Zhixuan Shen et.al.|[2605.10118](http://arxiv.org/abs/2605.10118)|null|
|**2026-05-11**|**Beyond Self-Play and Scale: A Behavior Benchmark for Generalization in Autonomous Driving**|Aron Distelzweig et.al.|[2605.10034](http://arxiv.org/abs/2605.10034)|null|
|**2026-05-08**|**123D: Unifying Multi-Modal Autonomous Driving Data at Scale**|Daniel Dauner et.al.|[2605.08084](http://arxiv.org/abs/2605.08084)|null|
|**2026-05-08**|**Active Embodiment Identification with Reinforcement Learning for Legged Robots**|Nico Bohlinger et.al.|[2605.08020](http://arxiv.org/abs/2605.08020)|null|
|**2026-05-05**|**SigLoMa: Learning Open-World Quadrupedal Loco-Manipulation from Ego-Centric Vision**|Shiyi Chen et.al.|[2605.03846](http://arxiv.org/abs/2605.03846)|null|
|**2026-05-05**|**SOAR: Real-Time Joint Optimization of Order Allocation and Robot Scheduling in Robotic Mobile Fulfillment Systems**|Yibang Tang et.al.|[2605.03842](http://arxiv.org/abs/2605.03842)|null|
|**2026-05-05**|**RoboAlign-R1: Distilled Multimodal Reward Alignment for Robot Video World Models**|Hao Wu et.al.|[2605.03821](http://arxiv.org/abs/2605.03821)|null|
|**2026-05-04**|**Enhancing RL Generalizability in Robotics through SHAP Analysis of Algorithms and Hyperparameters**|Lingxiao Kong et.al.|[2605.02867](http://arxiv.org/abs/2605.02867)|null|
|**2026-05-01**|**Learning while Deploying: Fleet-Scale Reinforcement Learning for Generalist Robot Policies**|Yi Wang et.al.|[2605.00416](http://arxiv.org/abs/2605.00416)|null|
|**2026-04-29**|**ATLAS: An Annotation Tool for Long-horizon Robotic Action Segmentation**|Sergej Stanovcic et.al.|[2604.26637](http://arxiv.org/abs/2604.26637)|null|
|**2026-04-28**|**KinDER: A Physical Reasoning Benchmark for Robot Learning and Planning**|Yixuan Huang et.al.|[2604.25788](http://arxiv.org/abs/2604.25788)|null|
|**2026-04-23**|**X2-N: A Transformable Wheel-legged Humanoid Robot with Dual-mode Locomotion and Manipulation**|Yan Ning et.al.|[2604.21541](http://arxiv.org/abs/2604.21541)|null|
|**2026-04-23**|**Learn Weightlessness: Imitate Non-Self-Stabilizing Motions on Humanoid Robot**|Yucheng Xin et.al.|[2604.21351](http://arxiv.org/abs/2604.21351)|null|
|**2026-04-14**|**Tree Learning: A Multi-Skill Continual Learning Framework for Humanoid Robots**|Yifei Yan et.al.|[2604.12909](http://arxiv.org/abs/2604.12909)|null|
|**2026-04-14**|**A hierarchical spatial-aware algorithm with efficient reinforcement learning for human-robot task planning and allocation in production**|Jintao Xue et.al.|[2604.12669](http://arxiv.org/abs/2604.12669)|null|
|**2026-04-14**|**Safe reinforcement learning with online filtering for fatigue-predictive human-robot task planning and allocation in production**|Jintao Xue et.al.|[2604.12667](http://arxiv.org/abs/2604.12667)|null|
|**2026-04-14**|**FeaXDrive: Feasibility-aware Trajectory-Centric Diffusion Planning for End-to-End Autonomous Driving**|Baoyun Wang et.al.|[2604.12656](http://arxiv.org/abs/2604.12656)|null|
|**2026-04-14**|**A Comparison of Reinforcement Learning and Optimal Control Methods for Path Planning**|Qiang Le et.al.|[2604.12628](http://arxiv.org/abs/2604.12628)|null|
|**2026-04-14**|**Whole-Body Mobile Manipulation using Offline Reinforcement Learning on Sub-optimal Controllers**|Snehal Jauhri et.al.|[2604.12509](http://arxiv.org/abs/2604.12509)|null|
|**2026-04-14**|**A Heterogeneous Dual-Network Framework for Emergency Delivery UAVs: Communication Assurance and Path Planning Coordination**|Ping Huang et.al.|[2604.12501](http://arxiv.org/abs/2604.12501)|null|
|**2026-04-11**|**MoRI: Mixture of RL and IL Experts for Long-Horizon Manipulation Tasks**|Yaohang Xu et.al.|[2604.10165](http://arxiv.org/abs/2604.10165)|null|
|**2026-04-10**|**Learning Vision-Language-Action World Models for Autonomous Driving**|Guoqing Wang et.al.|[2604.09059](http://arxiv.org/abs/2604.09059)|null|
|**2026-04-09**|**LAMP: Lift Image-Editing as General 3D Priors for Open-world Manipulation**|Jingjing Wang et.al.|[2604.08475](http://arxiv.org/abs/2604.08475)|null|
|**2026-04-09**|**HiRO-Nav: Hybrid ReasOning Enables Efficient Embodied Navigation**|He Zhao et.al.|[2604.08232](http://arxiv.org/abs/2604.08232)|null|
|**2026-04-09**|**ViVa: A Video-Generative Value Model for Robot Reinforcement Learning**|Jindi Lv et.al.|[2604.08168](http://arxiv.org/abs/2604.08168)|null|
|**2026-04-09**|**On-Policy Distillation of Language Models for Autonomous Vehicle Motion Planning**|Amirhossein Afsharrad et.al.|[2604.07944](http://arxiv.org/abs/2604.07944)|null|
|**2026-04-09**|**RoboAgent: Chaining Basic Capabilities for Embodied Task Planning**|Peiran Xu et.al.|[2604.07774](http://arxiv.org/abs/2604.07774)|null|
|**2026-04-08**|**Robots that learn to evaluate models of collective behavior**|Mathis Hocke et.al.|[2604.07303](http://arxiv.org/abs/2604.07303)|null|
|**2026-04-08**|**Learning-Based Strategy for Composite Robot Assembly Skill Adaptation**|Khalil Abuibaid et.al.|[2604.06949](http://arxiv.org/abs/2604.06949)|null|
|**2026-04-08**|**Sustainable Transfer Learning for Adaptive Robot Skills**|Khalil Abuibaid et.al.|[2604.06943](http://arxiv.org/abs/2604.06943)|null|
|**2026-04-08**|**Train-Small Deploy-Large: Leveraging Diffusion-Based Multi-Robot Planning**|Siddharth Singh et.al.|[2604.06598](http://arxiv.org/abs/2604.06598)|null|
|**2026-04-06**|**FlashSAC: Fast and Stable Off-Policy Reinforcement Learning for High-Dimensional Robot Control**|Donghu Kim et.al.|[2604.04539](http://arxiv.org/abs/2604.04539)|null|
|**2026-04-05**|**VA-FastNavi-MARL: Real-Time Robot Control with Multimedia-Driven Meta-Reinforcement Learning**|Yang Zhang et.al.|[2604.03998](http://arxiv.org/abs/2604.03998)|null|
|**2026-04-04**|**Drift-Based Policy Optimization: Native One-Step Policy Learning for Online Robot Control**|Yuxuan Gao et.al.|[2604.03540](http://arxiv.org/abs/2604.03540)|null|
|**2026-04-04**|**Optimizing Neurorobot Policy under Limited Demonstration Data through Preference Regret**|Viet Dung Nguyen et.al.|[2604.03523](http://arxiv.org/abs/2604.03523)|null|
|**2026-04-03**|**Sim2Real-AD: A Modular Sim-to-Real Framework for Deploying VLM-Guided Reinforcement Learning in Real-World Autonomous Driving**|Zilin Huang et.al.|[2604.03497](http://arxiv.org/abs/2604.03497)|null|
|**2026-04-03**|**ARM: Advantage Reward Modeling for Long-Horizon Manipulation**|Yiming Mao et.al.|[2604.03037](http://arxiv.org/abs/2604.03037)|null|
|**2026-04-03**|**Learning Locomotion on Complex Terrain for Quadrupedal Robots with Foot Position Maps and Stability Rewards**|Matthew Hwang et.al.|[2604.02744](http://arxiv.org/abs/2604.02744)|null|
|**2026-04-03**|**ExploreVLA: Dense World Modeling and Exploration for End-to-End Autonomous Driving**|Zihao Sheng et.al.|[2604.02714](http://arxiv.org/abs/2604.02714)|null|
|**2026-04-03**|**Beyond Semantic Manipulation: Token-Space Attacks on Reward Models**|Yuheng Zhang et.al.|[2604.02686](http://arxiv.org/abs/2604.02686)|null|
|**2026-04-02**|**Tune to Learn: How Controller Gains Shape Robot Policy Learning**|Antonia Bronars et.al.|[2604.02523](http://arxiv.org/abs/2604.02523)|null|
|**2026-04-02**|**Bridging Discrete Planning and Continuous Execution for Redundant Robot**|Teng Yan et.al.|[2604.02021](http://arxiv.org/abs/2604.02021)|null|
|**2026-04-01**|**Deep Reinforcement Learning for Robotic Manipulation under Distribution Shift with Bounded Extremum Seeking**|Shaifalee Saxena et.al.|[2604.01142](http://arxiv.org/abs/2604.01142)|null|
|**2026-03-31**|**Generalizable Dense Reward for Long-Horizon Robotic Tasks**|Silong Yong et.al.|[2604.00055](http://arxiv.org/abs/2604.00055)|null|
|**2026-03-31**|**Hybrid Framework for Robotic Manipulation: Integrating Reinforcement Learning and Large Language Models**|Md Saad et.al.|[2603.30022](http://arxiv.org/abs/2603.30022)|null|
|**2026-03-30**|**SOLE-R1: Video-Language Reasoning as the Sole Reward for On-Robot Reinforcement Learning**|Philip Schroeder et.al.|[2603.28730](http://arxiv.org/abs/2603.28730)|null|
|**2026-03-30**|**Critic-Free Deep Reinforcement Learning for Maritime Coverage Path Planning on Irregular Hexagonal Grids**|Carlos S. Sepúlveda et.al.|[2603.28385](http://arxiv.org/abs/2603.28385)|null|
|**2026-03-30**|**CARLA-Air: Fly Drones Inside a CARLA World -- A Unified Infrastructure for Air-Ground Embodied Intelligence**|Tianle Zeng et.al.|[2603.28032](http://arxiv.org/abs/2603.28032)|null|
|**2026-03-30**|**Flip Stunts on Bicycle Robots using Iterative Motion Imitation**|Jeonghwan Kim et.al.|[2603.27944](http://arxiv.org/abs/2603.27944)|null|
|**2026-04-01**|**D-SPEAR: Dual-Stream Prioritized Experience Adaptive Replay for Stable Reinforcement Learning in Robotic Manipulation**|Yu Zhang et.al.|[2603.27346](http://arxiv.org/abs/2603.27346)|null|
|**2026-04-01**|**Where-to-Learn: Analytical Policy Gradient Directed Exploration for On-Policy Robotic Reinforcement Learning**|Leixin Chang et.al.|[2603.27317](http://arxiv.org/abs/2603.27317)|null|
|**2026-03-31**|**Neuro-Cognitive Reward Modeling for Human-Centered Autonomous Vehicle Control**|Zhuoli Zhuang et.al.|[2603.25968](http://arxiv.org/abs/2603.25968)|null|
|**2026-03-26**|**Persistent Robot World Models: Stabilizing Multi-Step Rollouts via Reinforcement Learning**|Jai Bardhan et.al.|[2603.25685](http://arxiv.org/abs/2603.25685)|null|
|**2026-03-26**|**Modernising Reinforcement Learning-Based Navigation for Embodied Semantic Scene Graph Generation**|Roman Kueble et.al.|[2603.25415](http://arxiv.org/abs/2603.25415)|null|
|**2026-03-26**|**Integrating Deep RL and Bayesian Inference for ObjectNav in Mobile Robotics**|João Castelo-Branco et.al.|[2603.25366](http://arxiv.org/abs/2603.25366)|null|
|**2026-03-26**|**Distributed Real-Time Vehicle Control for Emergency Vehicle Transit: A Scalable Cooperative Method**|WenXi Wang et.al.|[2603.25000](http://arxiv.org/abs/2603.25000)|null|
|**2026-03-26**|**COIN: Collaborative Interaction-Aware Multi-Agent Reinforcement Learning for Self-Driving Systems**|Yifeng Zhang et.al.|[2603.24931](http://arxiv.org/abs/2603.24931)|null|
|**2026-03-25**|**DreamerAD: Efficient Reinforcement Learning via Latent World Model for Autonomous Driving**|Pengxuan Yang et.al.|[2603.24587](http://arxiv.org/abs/2603.24587)|null|
|**2026-03-25**|**Knowledge-Guided Manipulation Using Multi-Task Reinforcement Learning**|Aditya Narendra et.al.|[2603.24083](http://arxiv.org/abs/2603.24083)|null|
|**2026-03-24**|**Learning Multi-Agent Local Collision-Avoidance for Collaborative Carrying tasks with Coupled Quadrupedal Robots**|Francesca Bray et.al.|[2603.23278](http://arxiv.org/abs/2603.23278)|null|
|**2026-03-24**|**Path Planning and Reinforcement Learning-Driven Control of On-Orbit Free-Flying Multi-Arm Robots**|Álvaro Belmonte-Baeza et.al.|[2603.23182](http://arxiv.org/abs/2603.23182)|null|
|**2026-03-24**|**Grounding Sim-to-Real Generalization in Dexterous Manipulation: An Empirical Study with Vision-Language-Action Models**|Ruixing Jin et.al.|[2603.22876](http://arxiv.org/abs/2603.22876)|null|
|**2026-03-23**|**CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation**|Max Fu et.al.|[2603.22435](http://arxiv.org/abs/2603.22435)|null|
|**2026-03-23**|**DexDrummer: In-Hand, Contact-Rich, and Long-Horizon Dexterous Robot Drumming**|Hung-Chieh Fang et.al.|[2603.22263](http://arxiv.org/abs/2603.22263)|null|
|**2026-03-23**|**Closed-Loop Verbal Reinforcement Learning for Task-Level Robotic Planning**|Dmitrii Plotnikov et.al.|[2603.22169](http://arxiv.org/abs/2603.22169)|null|
|**2026-03-23**|**MEVIUS2: Practical Open-Source Quadruped Robot with Sheet Metal Welding and Multimodal Perception**|Kento Kawaharazuka et.al.|[2603.22031](http://arxiv.org/abs/2603.22031)|null|
|**2026-03-22**|**Dynasto: Validity-Aware Dynamic-Static Parameter Optimization for Autonomous Driving Testing**|Dmytro Humeniuk et.al.|[2603.21427](http://arxiv.org/abs/2603.21427)|null|
|**2026-03-22**|**Anatomical Prior-Driven Framework for Autonomous Robotic Cardiac Ultrasound Standard View Acquisition**|Zhiyan Cao et.al.|[2603.21134](http://arxiv.org/abs/2603.21134)|null|
|**2026-03-21**|**Speedup Patch: Learning a Plug-and-Play Policy to Accelerate Embodied Manipulation**|Zhichao Wu et.al.|[2603.20658](http://arxiv.org/abs/2603.20658)|null|
|**2026-03-20**|**AGILE: A Comprehensive Workflow for Humanoid Loco-Manipulation Learning**|Huihua Zhao et.al.|[2603.20147](http://arxiv.org/abs/2603.20147)|null|
|**2026-03-20**|**Generalized Task-Driven Design of Soft Robots via Reduced-Order FEM-based Surrogate Modeling**|Yao Yao et.al.|[2603.19794](http://arxiv.org/abs/2603.19794)|null|
|**2026-03-19**|**Markov Potential Game and Multi-Agent Reinforcement Learning for Autonomous Driving**|Huiwen Yan et.al.|[2603.19188](http://arxiv.org/abs/2603.19188)|null|
|**2026-03-20**|**Articulated-Body Dynamics Network: Dynamics-Grounded Prior for Robot Learning**|Sangwoo Shin et.al.|[2603.19078](http://arxiv.org/abs/2603.19078)|null|
|**2026-03-19**|**Scaling Sim-to-Real Reinforcement Learning for Robot VLAs with Generative 3D Worlds**|Andrew Choi et.al.|[2603.18532](http://arxiv.org/abs/2603.18532)|null|
|**2026-03-18**|**DriveVLM-RL: Neuroscience-Inspired Reinforcement Learning with Vision-Language Models for Safe and Deployable Autonomous Driving**|Zilin Huang et.al.|[2603.18315](http://arxiv.org/abs/2603.18315)|null|
|**2026-03-18**|**EVA: Aligning Video World Models with Executable Robot Actions via Inverse Dynamics Rewards**|Ruixiang Wang et.al.|[2603.17808](http://arxiv.org/abs/2603.17808)|null|
|**2026-03-18**|**Interpreting Context-Aware Human Preferences for Multi-Objective Robot Navigation**|Tharun Sethuraman et.al.|[2603.17510](http://arxiv.org/abs/2603.17510)|null|
|**2026-03-18**|**Recurrent Reasoning with Vision-Language Models for Estimating Long-Horizon Embodied Task Progress**|Yuelin Zhang et.al.|[2603.17312](http://arxiv.org/abs/2603.17312)|null|
|**2026-03-18**|**WINFlowNets: Warm-up Integrated Networks Training of Generative Flow Networks for Robotics and Machine Fault Adaptation**|Zahin Sufiyan et.al.|[2603.17301](http://arxiv.org/abs/2603.17301)|null|
|**2026-03-17**|**Learning Whole-Body Control for a Salamander Robot**|Mengze Tian et.al.|[2603.16683](http://arxiv.org/abs/2603.16683)|null|
|**2026-03-17**|**When Should a Robot Think? Resource-Aware Reasoning via Reinforcement Learning for Embodied Robotic Decision-Making**|Jun Liu et.al.|[2603.16673](http://arxiv.org/abs/2603.16673)|null|
|**2026-03-17**|**Large Reward Models: Generalizable Online Robot Reward Generation with Vision-Language Models**|Yanru Wu et.al.|[2603.16065](http://arxiv.org/abs/2603.16065)|null|
|**2026-03-16**|**CorrectionPlanner: Self-Correction Planner with Reinforcement Learning in Autonomous Driving**|Yihong Guo et.al.|[2603.15771](http://arxiv.org/abs/2603.15771)|null|
|**2026-03-16**|**From Passive Observer to Active Critic: Reinforcement Learning Elicits Process Reasoning for Robotic Manipulation**|Yibin Liu et.al.|[2603.15600](http://arxiv.org/abs/2603.15600)|null|
|**2026-03-16**|**KiRAS: Keyframe Guided Self-Imitation for Robust and Adaptive Skill Learning in Quadruped Robots**|Xiaoyi Wei et.al.|[2603.15179](http://arxiv.org/abs/2603.15179)|null|
|**2026-03-16**|**PerlAD: Towards Enhanced Closed-loop End-to-end Autonomous Driving with Pseudo-simulation-based Reinforcement Learning**|Yinfeng Gao et.al.|[2603.14908](http://arxiv.org/abs/2603.14908)|null|
|**2026-03-16**|**RealVLG-R1: A Large-Scale Real-World Visual-Language Grounding Benchmark for Robotic Perception and Manipulation**|Linfei Li et.al.|[2603.14880](http://arxiv.org/abs/2603.14880)|null|
|**2026-03-16**|**Ego to World: Collaborative Spatial Reasoning in Embodied Systems via Reinforcement Learning**|Heng Zhou et.al.|[2603.14811](http://arxiv.org/abs/2603.14811)|null|
|**2026-03-15**|**HomeGuard: VLM-based Embodied Safeguard for Identifying Contextual Risk in Household Task**|Xiaoya Lu et.al.|[2603.14367](http://arxiv.org/abs/2603.14367)|null|

## Imitation Learning & SFT

| Publish Date | Title | Authors | PDF | Code | 摘要 |
|:---------|:-----------------------|:---------|:------|:------|:-------------------------------------|
|**2026-12-04**|**StereoViT: Stereo Vision Transformer for Robust Robot Manipulation**|Dingxi Zhang et.al.|[2612.07985](http://arxiv.org/abs/2612.07985)|null|<think> 好的，我现在需要帮用户精简总结这篇论文，按照要求的格式来。首先，用户给了一个论文的标题和摘要，我得仔细理解内容。  论文标题是StereoViT，主要讲的是用Transformer处理立体视觉，用于机器人抓取。问题部分应该是立体视觉在机器人抓取中的应用存在哪些问题。根据摘要，问题在于现有的立体模型依赖成本体积、特征战损和迭代细化，导致中间特征难以直接复用，而且缺乏广泛采用的特征主干网络。  接下来是方法，StereoViT的核心创新点。摘要提到他们用预训练的ViT编码每个视图，然后用Transformer解码器关联双目视图，单次前向传递预测视差。这样简化了流程，同时保持特征可转移性。结论部分需要说明结果，比如在多个数据集上表现最好，速度更快，特征冻结后效果也不错，实际测试也验证了优势。  用户要求突出核心创新点，避免技术细节，所以需要把关键点提炼出来，比如ViT预训练、单阶段预测、特征复用。然后按照问题、方法、结论的顺序，控制在300字以内，同一行，无换行符。  检查一下是否符合要求：问题部分是否准确，方法是否抓住创新，结论是否有数据支持。确保没有技术细节，比如具体的模型结构或训练步骤。然后组合成一行，用【】括起来，中间用空格分隔，不用换行。确认字数，确保不超过限制。最后检查有没有遗漏的关键点，比如多数据集比较和实际实验结果。 </think> 【问题】立体视觉在机器人抓取中缺乏高效特征主干网络，现有方法依赖复杂迭代流程导致特征复用困难；【方法】StereoViT采用预训练ViT单阶段编码双目视图并通过Transformer关联预测视差，实现特征高效复用与端到端训练；【结论】在KITTI、ETH3D等基准中精度最优且速度提升1.5-4.8%，冻结特征在RoboTwin 2.0上表现优于扩散模型，实际场景验证有效提升抓取成功率。|
|**2026-12-04**|**LiteVA: A Compact Task-Conditioned Vision-Action Policy for Real-Time Industrial Manipulation**|Bo Zhan et.al.|[2612.07734](http://arxiv.org/abs/2612.07734)|null|<think> 好的，用户让我总结这篇论文，要求按照【问题】【方法】，总字数控制在300字以内，用中文，突出核心创新点，避免技术细节。首先，我需要仔细阅读论文摘要，找出关键点。  问题部分应该说明当前VLA模型的问题。论文提到，通用VLA模型参数量大，用于工业环境时，上游调度已经指定任务，语言 grounding 是多余的，控制器只需处理视觉和本体感觉输入。所以问题就是通用模型冗余，效率低，参数多。  方法部分要提炼创新点。LiteVA的核心是精简，用9.54M参数，替换语言为任务ID，资源集中在感知和控制。具体方法包括预训练的ConvNeXt V2 Atto编码器，prefix MoT融合，flow-matching行动片段，以及本体感觉的先验学习。还要提到在Jetson上的性能，推理快，符合实时要求。  结论部分需要总结效果。在仿真环境中，成功率达78.5%，比SmolVLA高48.2个百分点，参数少47倍。物理环境中67/100成功，50/100。推理速度14.2ms，快8倍，符合30Hz控制器。结论是紧凑的任务条件政策对工业有效。  检查格式是否严格按照要求，所有内容在同一行，没有换行，不包含其他解释。确保核心创新点突出，比如参数减少、任务ID替代语言、实时性能提升。避免技术细节如具体模型结构，只保留关键方法。字数要控制，可能需要精简语言，比如“流匹配行动片段”可能可以简化为“流匹配行动模块”或直接保留。最后确保总字数在300以内，现在大概估算一下，问题、方法、结论各一段，每段大约100字左右，应该没问题。 </think> 【问题】通用VLA模型参数量大且冗余，工业场景中任务已由上游调度指定，语言 grounding 无效且控制器需优化视觉-本体感觉到动作的映射效率低；【方法】LiteVA通过9.54M参数构建任务条件化政策，以任务ID替代语言输入，整合ConvNeXt V2 Atto编码器、prefix MoT融合、流匹配行动模块及本体感觉先验学习提升感知控制精度，优化TensorRT推理实现14.2ms实时响应；【结论】仿真环境成功率78.|
|**2026-12-04**|**VarValve: An Adjustable Membrane Valve for Fluidic Control in Soft Robots**|Nikola Velimirović et.al.|[2612.07501](http://arxiv.org/abs/2612.07501)|null|<think> 嗯，用户让我用中文精简总结一篇论文，格式是【问题】【方法】，总字数控制在300字以内。首先，我需要仔细阅读用户提供的论文摘要，找出核心问题和创新方法。  论文标题是VarValve: An Adjustable Membrane Valve for Fluidic Control in Soft Robots。摘要里提到，现有的膜阀在制造时座位几何固定，导致无法适应压力和流量需求的变化，制造误差也会影响性能。问题应该就是传统膜阀无法灵活调整，无法适应不同的流体控制需求。  接下来看方法部分。论文提出VarValve，通过螺纹接口调整座位高度，从而改变阀门的关闭和过渡压力。他们测试了64种座位高度，拟合了模型，并发现随着高度增加，压力参数显著上升，固定阻力保持稳定。负高度调整效果不佳，但动态行为需要进一步测试。  用户要求突出核心创新点，避免技术细节。所以需要把问题和方法简洁地表达出来，不涉及具体测试数据，比如64种高度、具体kPa数值这些可能属于技术细节，可以省略。核心创新是螺纹可调座位高度，实现压力匹配。  还要注意格式，严格按照【问题】【方法】，所有内容在同一行，不要换行，没有其他解释。字数要控制在300字以内，但用户给的例子已经比较简洁，可能需要检查是否超过。  现在检查是否符合要求：问题部分是否准确，方法是否突出创新点。确保没有技术细节，比如具体的测试次数和压力数值。然后组合成两行，中间用逗号分隔，不换行。确认总字数是否在限制内。 </think> 【问题】流体控制用软机器人膜阀因固定座位几何无法适应压力流量需求且受制造误差影响【方法】VarValve通过螺纹接口调整膜阀座位高度实现压力匹配，验证了可调结构对关闭和过渡压力的显著调控作用且固定阻力稳定【结论】|
|**2026-12-04**|**From Expert Paths to Task Failure: Visual Backdoors in MoE Robot Policies**|Linghan Chen et.al.|[2612.07000](http://arxiv.org/abs/2612.07000)|null|<think> 好的，我需要帮用户用中文精简总结这篇论文，严格按照给定的格式，控制在300字以内。首先，用户要求突出核心创新点，避免技术细节，所以我要先理解论文的主要内容和结构。  论文标题是“从专家路径到任务失败：MoE机器人策略中的视觉后门”，摘要里提到MoE（混合专家）的视觉语言行动策略在存在视觉触发的情况下可能被利用，导致任务失败，但保持干净任务的能力。他们提出了RouteTrap框架，有两个互补的设计：一是通过触发条件激活特定专家并施加任务破坏的监督，二是通过局部门分布匹配和端到端流速度蒸馏来保持干净行为。  用户需要的问题、方法、结论三个部分，每个部分要简洁。首先问题部分要说明MoE策略在视觉触发下的脆弱性，即使干净输入表现好，但存在后门可能。方法部分要突出RouteTrap的两个设计，一个是触发激活专家和动作监督，另一个是保持干净行为的匹配和蒸馏。结论部分要总结效果，比如在HiMoE-VLA上表现，以及与其他基线的比较。  需要确保总字数在300字以内，并且所有内容在同一行，不换行，没有其他解释。要检查是否符合格式要求，是否有遗漏核心创新点，比如触发激活专家和门分布匹配，以及蒸馏方法。同时要避免技术细节，比如具体的实验设置（如40个任务）可能可以简化，但用户给的例子中提到了，所以可能需要保留关键数据。  现在组织语言，确保每个部分准确，不超过字数限制。可能需要多次调整，比如问题部分要简明，方法部分分两点，结论部分强调效果和对比。检查是否有重复或冗余，确保核心点突出。 </think> 问题：MoE视觉语言行动策略在视觉触发下存在隐蔽后门导致任务失败，但保持干净任务能力；方法：RouteTrap框架通过触发条件激活干扰专家并施加破坏性动作监督，结合门分布匹配和流速度蒸馏约束干净行为；结论：在HiMoE-VLA上实现92.5-98.8%清洁任务成功率，触发下仅0-0.2%，优于基线且触发本身不引发问题，最终政策可恢复任务完成。|
|**2026-12-04**|**Physics-Aware Generative Trajectory Planning at the Limits of Vehicle Handling**|Seokjun Lee et.al.|[2612.06910](http://arxiv.org/abs/2612.06910)|null|<think> 好的，我需要帮用户精简总结这篇论文，按照【问题】【方法】，总字数控制在300字以内。首先，我得仔细阅读用户提供的论文摘要，抓住核心问题和方法。  论文标题是“Physics-Aware Generative Trajectory Planning at the Limits of Vehicle Handling”，摘要里提到现有的生成式运动规划虽然能复现演示轨迹，但几何精度不保证轮胎力，认证的路径不一定可靠，尤其在车辆操控极限下问题更严重。作者提出了一种基于物理的流匹配规划器，生成白化的初始状态约束主系数，这样生成误差在加速度和轮胎力需求上较小，同时保持测量的位姿和速度。他们还开发了可微的可行性模型，包含逆动力学、轮荷转移、摩擦椭圆、轮胎接触路障、动力和转向限制，来认证每个计划并定义终端投影，通过二次规划纠正系数。此外，模型还指导训练，通过摩擦惩罚和强化学习微调，推动生成器向可行样本移动。实验显示，在闭环比赛中，他们的方法重置次数少，延迟低，而其他方法表现差，说明认证规划必须在闭环中验证。  用户要求突出核心创新点，避免技术细节。所以需要把问题和方法分别提炼。问题部分要说明现有规划的不足，尤其是在极限情况下的不可靠。方法部分要强调物理感知的流匹配、白化系数、可微模型和闭环验证。结论部分可能用户没要求，但根据格式可能不需要，用户给的示例里只有问题和方法。不过用户给的示例输出是【问题】【方法】，所以可能不需要结论。需要检查用户的要求，用户确实要求严格按照【问题】【方法】，总字数300以内，所以可能只需要问题和方法。  现在要确保不换行，所有内容在同一行，用中文，精简。可能需要合并句子，比如问题部分：生成式运动规划在车辆操控极限下几何精度不足，导致轮胎力不可行且闭环执行不可靠。方法部分：提出物理感知流匹配规划器，生成白化初始状态约束主系数，结合可微可行性模型（逆动力学、轮荷转移、摩擦椭圆等）认证路径并纠正系数，通过摩擦惩罚和强化学习优化，闭环验证显示显著优势。  需要检查字数，确保不超过300字。可能还需要进一步精简，比如“生成白化初始状态约束主系数”可以简化为“|
|**2026-12-03**|**StyleWarp: Phase-Aligned Gait Models for Stylized, Velocity-Controllable Robot Locomotion**|David Müller et.al.|[2612.06111](http://arxiv.org/abs/2612.06111)|null|<think> 好的，我需要帮用户精简总结这篇论文。首先，用户的要求很明确，要严格按照【问题】【方法】，总字数控制在300字以内，并且突出核心创新点，避免技术细节。同时，格式必须严格，所有内容在同一行，不要换行符和其他解释。  先看论文标题和摘要。标题是关于StyleWarp，使用相位对齐的步态模型，为风格化、速度可控的机器人运动。摘要里提到的问题包括动画师只能制作少量步态周期，不同形态的机器人难以统一处理，现有方法如运动混合、程序化步态生成和对抗模仿学习都有缺陷。  接下来，问题部分需要总结这些痛点。核心问题应该是：机器人需要可信、风格化的步态，但动画师提供的少量步态周期在形态不同、速度变化时难以有效应用，现有方法存在对齐问题或风格退化。  方法部分要突出StyleWarp的两个阶段：首先用编码器-解码器模型加相位扭曲训练，对齐少量步态到连续速度命令；然后通过强化学习政策跟踪参考。创新点在于联合训练模型和相位调整，以及跨形态的速度控制。  结论部分需要说明实验结果，比如在模拟和真实环境中优于现有方法，且能从少量数据生成风格化步态。  现在要确保语言简洁，不包含技术细节。比如，提到“训练联合编码器-解码器模型”而不是详细说明架构。同时检查字数，确保不超过300字。最后严格按照格式输出，所有内容在同一行，无换行，无其他解释。 </think> 【问题】机器人需可信风格化步态且实现速度控制，但动画师提供的少量步态周期存在形态差异、速度适应性差、现有方法对齐困难及风格退化问题；【方法】StyleWarp两阶段框架：1）联合训练带相位扭曲的编码器-解码器步态模型对齐稀疏步态至连续速度命令；2）强化学习策略跟踪模型生成的参考轨迹；【结论】在三种形态机器人上实现更可信的步态生成和精准速度跟踪，且仅需少量步态数据即可在100STYLE模拟人上复现风格化可控运动。|
|**2026-12-03**|**Fast-RUA: Post-Training a Real-Time Robot-Use Agent**|Yanjiang Guo et.al.|[2612.06021](http://arxiv.org/abs/2612.06021)|null|<think> 好的，我现在需要处理用户的查询，帮他总结一篇论文。首先，我得仔细阅读用户的要求。用户希望用中文精简总结论文，严格按照【问题】【方法】，总字数控制在300字以内。而且要突出核心创新点，避免技术细节，直接输出总结内容，严格按照格式，同一行内，不要换行符和其他解释。  首先，我需要解析论文的摘要内容。论文标题是Fast-RUA: Post-Training a Real-Time Robot-Use Agent。摘要里提到，机器人使用代理（RUAs）在机械抓取上表现强，但有两个主要障碍：依赖前沿专用模型和高推理延迟导致任务完成时间过长。他们的解决方案是Fast-RUA，基于开源模型，两个设计选择：一是让模型直接调用专用3D感知工具，减少空间推理负担；二是通过监督微调（SFT）和强化学习（RL）训练Qwen模型，使推理更简洁，缩短推理时间，实现一秒内工具调用。实验结果显示在LIBERO和RoboLab上表现优于其他模型。  接下来，我需要按照用户指定的格式来总结。问题部分要简明扼要，指出RUAs的两大障碍。方法部分要突出核心创新点：调用3D工具和SFT+RL优化推理。结论部分要说明实验结果，比如效率提升和性能指标。同时要注意字数限制，控制在300字以内，并且所有内容在同一行，没有换行符。  需要注意用户强调避免技术细节，所以不能深入解释SFT和RL的具体步骤，只需提到方法的关键点。同时要确保核心创新点突出，比如专用工具调用和优化推理流程。另外，用户要求严格按照格式，所以必须检查是否有遗漏的部分，比如是否每个部分都正确对应，有没有多余的解释。  现在开始组织语言。问题部分：“机器人使用代理（RUAs）部署面临依赖专用模型和高推理延迟问题”。方法部分：“Fast-RUA基于开源模型，创新点：1. 直接调用3D感知工具减少空间推理；2. 通过监督微调（SFT）+强化学习（RL）优化推理，缩短训练和响应时间”。结论部分：“实验表明，LIBERO上30次RL迭代达88.76%，优于GPT-6 Astra；RoboLab零样本成功率提升至50.8%，支持实时长任务执行”。  检查字数，确保不超过300|
|**2026-12-03**|**The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences**|Tuan Van Vo et.al.|[2612.05956](http://arxiv.org/abs/2612.05956)|null|<think> 好的，我需要帮用户用中文精简总结这篇论文，严格按照问题、方法、结论的格式，控制在300字以内。首先，我得仔细阅读用户提供的摘要和具体要求。  用户给的论文标题是“The Camera Changes the Image, Not the Physics: Learning Robot Policies from View-Independent Consequences”，摘要里提到的问题是当相机移动后，机器人策略失效，但任务本身没变。现有方法处理成感知问题，比如重绘视图或特征对齐，但没判断动作的后果是否正确。他们的创新点是判断动作的后果，而不是视图本身。ViCoL方法通过Consequence Teacher和Critic来监督策略，在测试时只用策略，效果更好。结论是ViCoL更鲁棒，尤其在多步任务和多种扰动下表现好，说明学习动作后果而非视图能提升鲁棒性。  用户要求突出核心创新点，避免技术细节，直接输出总结，严格按照格式，同一行，无换行，不加其他解释。需要检查是否符合字数限制，同时确保问题、方法、结论清晰，没有多余内容。  现在需要将问题、方法、结论分别提炼出来。问题部分要说明相机移动导致策略失效，现有方法处理方式的问题。方法部分要概括ViCoL的核心，即用后果判断而非视图，Consequence Teacher和Critic的作用，以及测试时只用策略。结论部分强调效果提升，适用范围和核心结论。  注意语言要简洁，避免技术术语过多。例如，“Consequence Teacher”可以译为“后果教师”，“Critic”译为“批评家”或“评判者”。确保每个部分不超过一两句话，总字数控制在300以内。  最后检查格式是否正确，是否在同一行，没有换行符，没有其他解释。可能需要调整用词，确保准确性和简洁性。 </think> 问题：机器人策略因相机移动失效但任务未变，现有方法错误归因于感知问题；方法：ViCoL通过后果教师聚合多视角预测构建独立视图的后果评判，用冻结的后果批评家仅根据状态和动作预测后果监督策略，测试时仅需策略；结论：ViCoL在24项RoboCasa任务中使Diffusion Policy等更鲁棒，实机多步任务成功率倍增，有效应对七类扰动，证明学习动作后果而非视图能提升策略泛化性。|
|**2026-12-02**|**WARM-T: A Whole Arm Teleoperation Framework for Dexterous Manipulation and Robot Learning**|Liyou Zhou et.al.|[2612.03667](http://arxiv.org/abs/2612.03667)|null|<think> 好的，我现在需要处理用户的查询，帮他精简总结一篇论文。首先，我得仔细阅读用户的要求。用户希望用中文，按照【问题】【方法】，总字数控制在300字以内，并且严格按照指定格式输出，所有内容在同一行，不要换行和其他解释。  首先，我得确定论文的核心内容。论文标题是WARM-T，一个用于灵巧抓取和机器人学习的全臂远程操控框架。摘要里提到现有的解决方案依赖手部姿态到末端执行器的映射，这在冗余机械臂中无效，因为需要零空间控制。WARM-T通过虚拟模型控制来弥合人臂和机械臂的形态差异，支持单算法控制不同机械臂，强调零空间控制和低延迟，数据可用于训练自主策略，软件开源。  接下来，我需要按照用户给的格式来组织内容。问题部分要指出现有方法的不足，即依赖手部姿态映射，无法处理冗余机械臂的零空间控制。方法部分要突出WARM-T的创新点：虚拟模型控制，单算法跨机械臂，零空间和低延迟，数据用于训练策略，开源。  然后要注意字数限制，确保总字数不超过300。同时要避免技术细节，突出核心创新点。比如，不需要详细说明虚拟模型控制的具体实现，只需提到其作用。用户还强调不要换行，所以必须将所有内容放在同一行，用空格分隔各部分。  现在检查是否符合所有要求：格式正确，问题、方法清晰，核心创新点突出，字数控制。可能需要注意术语的准确翻译，比如“null-space control”翻译为“零空间控制”是合适的。最后确认链接是否需要包含，但用户示例中没有，所以可能不需要。确保没有多余的解释，严格按照用户提供的结构输出。 </think> 【问题】现有远程操控依赖手部姿态映射，难以处理冗余机械臂的零空间控制需求【方法】提出WARM-T框架，通过虚拟模型控制弥合人机臂形态差异，支持单算法跨机械臂操控，强化零空间控制与低延迟特性，所采集数据可用于训练自主抓取策略，软件开源【结论】|
|**2026-12-02**|**PACR: Physics-Aware Constraint Regularization for Bridging the Planning-to-Execution Gap in End-to-End Autonomous Driving**|Zhuding Liang et.al.|[2612.03194](http://arxiv.org/abs/2612.03194)|null|<think> 好的，我现在需要帮用户精简总结这篇论文，按照指定的格式：问题、方法、结论，总字数控制在300字以内。首先，我得仔细阅读用户提供的论文信息，特别是摘要部分，找出核心内容。  用户给的论文标题是PACR，全称是Physics-Aware Constraint Regularization，用于解决自动驾驶中规划到执行之间的差距。问题部分应该是在说现有的模仿学习虽然能规划路径，但无法确保轨迹符合车辆和道路的能力限制，导致执行时出现不可行的动作，比如过大的加速度或转向。现有的解决方法不够灵活，需要架构上的改动，而且忽略了不同的车辆平台和道路摩擦。  接下来是方法部分，用户提到PACR是一个插件式的框架，通过分析重建的运动和驱动需求，与目标能力限制进行归一化，建立统一的可行性边界ρ=1。它选择性惩罚局部违规，而不是全面抑制，这样保持了驾驶的灵活性，同时引导规划者生成可行的计划。此外，他们构建了Bench2Drive-PACR来验证在不同执行环境和条件下。  结论部分需要说明实验结果，比如减少了物理违规和控制器饱和，提高了轨迹跟踪和驾驶评分。用户强调要突出核心创新点，避免技术细节，所以需要简洁表达。  现在要检查是否符合格式要求：问题、方法、结论，每部分用方括号，内容在同一行，没有换行，总字数不超过300。可能需要注意术语的准确性和简洁性，比如“物理违规”和“控制器饱和”是关键点。同时要确保不遗漏PACR的插件式、选择性惩罚和统一可行性边界这些创新点。最后确认字数，确保不超过限制。 </think> [问题]自动驾驶规划与执行间存在能力限制不匹配导致不可行动作，现有方案架构侵入性强且环境适应性差[方法]提出PACR通过物理感知约束正则化统一匹配规划与执行能力边界，选择性惩罚局部违规以保留驾驶 agility，构建Bench2Drive-PACR验证多平台多摩擦场景[结论]实验证明PACR减少物理违规和控制器饱和，提升轨迹跟踪与驾驶评分。|
|**2026-12-01**|**Relate2Act: A Relationship-Conditioned Policy for Long-Horizon Manipulation**|Daniel Ekpo et.al.|[2612.02433](http://arxiv.org/abs/2612.02433)|null|<think> 好的，我现在需要处理用户的查询，他们希望我精简总结一篇论文，严格按照指定的格式，并且控制字数在300字以内。首先，我得仔细阅读用户提供的论文摘要，理解其中的核心问题和方法。  论文标题是“Relate2Act: A Relationship-Conditioned Policy for Long-Horizon Manipulation”，摘要里提到模仿学习在机器人操作任务中的应用，但长周期任务有挑战，因为政策需要跟踪任务进展并重新定位对象。用户的问题部分需要简明扼要地指出这个问题，可能需要总结为长周期任务中对象角色变化导致跟踪困难，影响执行效果。  接下来是方法部分，用户需要突出核心创新点。论文中提到Relate2Act是一个基于关系的策略，通过关系编码器预测命令及其来源和目标对象，使用关系编码器估计关系是否成立，跟踪任务进展并更新对象定位。扩散动作解码器则根据几何和关系生成动作。这些技术点需要简化，避免细节，比如提到关系编码器、扩散解码器，以及如何结合它们来处理长周期任务。  结论部分需要比较实验结果，比如在模拟环境中Relate2Act的成功率远高于3DDA，特别是在新组合任务中表现更好，实际任务中也有提升。这里要确保数据准确，并突出优势。  用户特别强调严格按照格式，所有内容在同一行，无换行符，无其他解释。需要检查字数，确保不超过300字。可能需要注意术语的准确性和简洁性，比如“关系编码器”和“扩散动作解码器”是否正确，以及实验结果的百分比是否正确引用。  现在需要将问题、方法、结论整合成三部分，每部分用方括号括起，用竖线分隔，保持连贯。可能需要多次调整措辞，确保核心创新点突出，比如强调关系条件化、动态对象定位、扩散解码器结合几何和关系等。同时避免技术细节，比如不深入解释编码器如何工作，只说明其作用。  最后检查格式是否符合要求，是否在同一行，没有多余空格或换行符，字数是否符合限制。可能需要多次精简，比如将“通过关系编码器估计关系有效性”简化为“关系编码器估计关系有效性”，确保每个部分简洁有力。 </think> [问题]长周期机器人操作任务中对象角色动态变化导致任务跟踪困难，影响多阶段动作|
|**2026-12-01**|**Validity Matters: Few-Shot Adaptive Curation of Simulation Trajectories for Sim-to-Real Robot Imitation Learning**|Shanshan Wang et.al.|[2612.01738](http://arxiv.org/abs/2612.01738)|null|<think> 好的，我现在需要帮用户总结这篇论文，按照指定的格式，问题、方法、结论，控制在300字以内，还要突出核心创新点，避免技术细节。首先，我得仔细阅读用户提供的论文信息。  论文标题是“Validity Matters: Few-Shot Adaptive Curation of Simulation Trajectories for Sim-to-Real Robot Imitation Learning”。摘要里提到，仿真环境生成的演示数据可能在真实环境中失败，因为动力学和控制条件不同。现有的评估方法需要物理机器人重复播放，成本高且限制反馈数据。他们提出了CAST框架，基于回放有效性，即演示在目标环境中成功完成的概率。CAST通过元训练在辅助环境中训练轨迹评估器，然后用少量真实回放标签调整预测头，评估所有演示的有效性。然后通过约束最优传输选择有效性和行为分布匹配的子集。实验在四个任务上表现更好。  用户要求突出核心创新点，避免技术细节。我需要把问题、方法、结论分别精简。问题部分要说明仿真演示在真实环境中的可靠性问题，传统评估成本高。方法部分要强调CAST框架，基于有效性评估，元学习和适应性调整，以及约束最优传输选择。结论是提升sim-to-real和sim-to-sim的转移效果。  需要检查字数，确保每部分简洁。比如问题部分：“仿真生成演示数据在真实环境中可靠性不足，传统物理回放评估成本高且反馈有限。”方法：“CAST框架通过元训练和少量标签自适应评估演示有效性，结合约束最优传输选择有效且覆盖行为的数据子集。”结论：“实验表明CAST显著提升机器人模仿学习在仿真转真实及跨仿真环境中的政策成功率。”  确保所有内容在同一行，无换行符，符合格式要求。现在组合起来，检查是否符合要求，有没有遗漏核心创新点，比如元训练、适应性调整、约束最优传输这些关键点是否突出。确认后输出。 </think> 问题：仿真生成演示数据在真实环境中可靠性不足，传统物理回放评估成本高且反馈有限。方法：CAST框架通过元训练和少量标签自适应评估演示有效性，结合约束最优传输选择有效且覆盖行为的数据子集。结论：实验表明CAST显著提升机器人模仿学习在仿真转真实及跨仿真环境中的政策成功率。|
|**2026-11-30**|**Deploying Embodied Model with Online Residual Imitation**|Qi Guo et.al.|[2611.40852](http://arxiv.org/abs/2611.40852)|null|<think> 嗯，用户让我总结这篇论文，按照问题、方法、结论的格式，控制在300字以内，还要突出核心创新点，避免技术细节。首先，我需要仔细阅读用户提供的论文摘要，找出关键点。  问题部分应该讲的是现有方法的不足。论文里提到传统流程需要分开训练、部署和再训练，而且部署时需要重新训练，这对大规模模型不实际。另外，残差模仿学习中的因果混淆问题，残差模块可能变成独立的克隆，抵消了基础模型的效果。所以问题应该是部署时的适应负担重和残差模块的退化问题。  方法部分，核心创新点是不要将基础模型的动作输入残差头，这样避免了内部访问、奖励函数设计和单独再训练。用户强调要避免技术细节，所以不用深入讲具体实现，只要说明这个做法的好处，比如快速见效，适用于各种模型类型。  结论部分需要总结效果，比如在模拟任务中成功率提升19-36%，真实任务从10%到53.3%，以及在公开挑战中获奖。还要提到适用于VLA、WAM等模型，包括黑盒模型。  现在要检查是否符合格式要求，所有内容在同一行，无换行，没有其他解释。用户可能希望快速获取核心信息，用于汇报或研究参考，所以需要简洁准确。可能用户是研究者或工程师，需要了解该方法的创新和效果，以便决定是否采用或进一步研究。  最后确保字数在300以内，语言精简，突出创新点和结果。检查有没有遗漏关键数据，比如具体提升百分比和挑战赛结果。确认问题、方法、结论的顺序正确，没有技术术语堆砌，直接点明核心。 </think> 问题：大规模预训练动作模型部署需适应且存在残差模块因因果混淆导致性能退化；方法：创新性省略残差头输入基础模型动作，消除内部访问和再训练需求，实现快速迭代；结论：成功提升各类模型在LIBERO-Plus、BEHAVIOR-1K及真实插座插入任务成功率19-36%至53.3%，GPT-6 Astra达99.6%，并在LeHome、EBiM挑战中夺冠。|
|**2026-11-27**|**Imagination Needs the Right History: World-Action Models versus VLAs for Long-Horizon Dexterous Bimanual Manipulation**|Ji Pei et.al.|[2611.37173](http://arxiv.org/abs/2611.37173)|null|
|**2026-11-27**|**Hand2Robot: An End-user Friendly Demonstration Collection Framework to Facilitate Home Deployment of Imitation Learning**|Moniruzzaman Akash et.al.|[2611.36978](http://arxiv.org/abs/2611.36978)|null|
|**2026-11-25**|**Ground Your Steps: Optimizing Sampling Schedules in Flow Matching Robot Policies**|Licheng Yang et.al.|[2611.34148](http://arxiv.org/abs/2611.34148)|null|
|**2026-11-25**|**WISER-RL: A Wake-Sleep Learning Mechanism for Robot Reinforcement Learning from One Demonstration**|Kwunhang Wong et.al.|[2611.34043](http://arxiv.org/abs/2611.34043)|null|
|**2026-11-24**|**Any2Act: Scaling In-Context Robot Learning from Heterogeneous Demonstrations**|Ziang Ren et.al.|[2611.32353](http://arxiv.org/abs/2611.32353)|null|
|**2026-11-24**|**Reading Geometric Anchors: Viewpoint Generalization in Imitation Learning for Robotic Manipulation with RGB-Only Deployment**|Chengyu Tao et.al.|[2611.32162](http://arxiv.org/abs/2611.32162)|null|
|**2026-11-23**|**VITA-WAM: Manifold-Aligned World-Action Modeling for Real-Time Robot Control**|Boqi Zhao et.al.|[2611.31195](http://arxiv.org/abs/2611.31195)|null|
|**2026-11-23**|**EmboEagle: An Efficient Agentic Embodied Framework for Long-horizon Robotic Manipulation**|Fan Xu et.al.|[2611.31173](http://arxiv.org/abs/2611.31173)|null|
|**2026-11-23**|**Boltz-Flow: Generating High-Quality Robot Action from Boltzmann Machine**|Hengzhi Jiang et.al.|[2611.31038](http://arxiv.org/abs/2611.31038)|null|
|**2026-11-23**|**RoboUniverse-10K: Toward the Scaling Era of Agentic Robotics via Real-to-Sim Environments**|Jinkun Liu et.al.|[2611.31002](http://arxiv.org/abs/2611.31002)|null|
|**2026-11-23**|**Generalizing Agentic Robotics via Multi-Teacher On-Policy Distillation**|Xinxin Liu et.al.|[2611.30997](http://arxiv.org/abs/2611.30997)|null|
|**2026-11-23**|**HIVE-Bench: Evaluating Patch-Level Visual Representations for Egocentric Robot Manipulation**|Qiwei Liang et.al.|[2611.30813](http://arxiv.org/abs/2611.30813)|null|
|**2026-11-19**|**UniVEP: Unifying Velocity and Endpoint Prediction for Robot Manipulation**|Zhengtu Liang et.al.|[2611.26103](http://arxiv.org/abs/2611.26103)|null|
|**2026-11-19**|**PAD: Policy-Aware Data Valuation for Autonomous Driving**|Chengkai Xu et.al.|[2611.25604](http://arxiv.org/abs/2611.25604)|null|
|**2026-11-16**|**Competent Autonomous Driving Through Fine Tuning Vision Language Action Models with Symbolic Traffic Rules**|Barkin Dagda et.al.|[2611.20648](http://arxiv.org/abs/2611.20648)|null|
|**2026-11-10**|**From Prediction to Action: Learning Physical Context for Deformable Linear Object Manipulation**|Chengxiao Dong et.al.|[2611.14274](http://arxiv.org/abs/2611.14274)|null|
|**2026-11-10**|**DexSeed: Expanding Human Hand-Object Interactions into Robot Demonstrations for Dexterous Policy Learning**|Huaijin Pi et.al.|[2611.14092](http://arxiv.org/abs/2611.14092)|null|
|**2026-11-05**|**Latent RL Priors for Data-Efficient Dexterous Manipulation**|Yixiao Wang et.al.|[2611.08458](http://arxiv.org/abs/2611.08458)|null|
|**2026-11-05**|**MOMASPLAT: Dynamic Novel-View Demonstration Augmentation for Mobile Manipulation**|Sateesh Kumar et.al.|[2611.08372](http://arxiv.org/abs/2611.08372)|null|
|**2026-11-05**|**Learning the Task or Learning the Verifier? Rethinking Criteria Exposure in Embodied Self-Improvement**|Wenbo Huang et.al.|[2611.08318](http://arxiv.org/abs/2611.08318)|null|
|**2026-11-05**|**Transformer-Based Trajectory Prescription for sEMG-Optimizing Robot-Mediated Rehabilitation**|Gabriel Parra et.al.|[2611.08295](http://arxiv.org/abs/2611.08295)|null|
|**2026-11-05**|**Reinforcing End-to-End Autonomous Driving Safety via Negative-Aware Planning in a Unified World-Action Model**|Zihao Zhang et.al.|[2611.08111](http://arxiv.org/abs/2611.08111)|null|
|**2026-11-05**|**Learning Robotic World Models with Semantic and Visual Feedback**|Hao Wu et.al.|[2611.07850](http://arxiv.org/abs/2611.07850)|null|
|**2026-11-05**|**Generate-then-Rank: Learning Symbolic Goal Interpretation for Embodied Agents**|Jisen Lei et.al.|[2611.07825](http://arxiv.org/abs/2611.07825)|null|
|**2026-11-04**|**Which Physical Tactile Cues Matter for Contact-Rich Imitation Learning? A Controlled Real-Robot Study**|Xuhao Qin et.al.|[2611.06673](http://arxiv.org/abs/2611.06673)|null|
|**2026-11-03**|**Correct Robots Before They Make Mistakes: Proactive Human-in-the-Loop Intervention via Preference Learning**|Xinkai Jiang et.al.|[2611.05667](http://arxiv.org/abs/2611.05667)|null|
|**2026-11-03**|**Spectrally Routed Diffusion Policy for Multi-Task Robotic Manipulation**|Mingcong Li et.al.|[2611.04477](http://arxiv.org/abs/2611.04477)|null|
|**2026-11-02**|**Visuo-tactile Diffusion Policy for Robotic Manipulation with Auxiliary Tactile Dynamics Prediction**|Kaihong Ouyang et.al.|[2611.02677](http://arxiv.org/abs/2611.02677)|null|
|**2026-10-29**|**SwapBot: Tool-Centric Robot Manipulation via Interchangeable End-Effectors and Tactile Sensing**|Yunchu Zhang et.al.|[2610.40646](http://arxiv.org/abs/2610.40646)|null|
|**2026-10-29**|**AcrossDEX 1.0: From Human Motion Pretraining to Bimanual Dexterous Manipulation across Hand Embodiments**|Xiaoyu Yang et.al.|[2610.40210](http://arxiv.org/abs/2610.40210)|null|
|**2026-10-29**|**Learning Safe Flow Matching Robot Policies from Binary Feasibility Oracles**|Jianming Ma et.al.|[2610.40075](http://arxiv.org/abs/2610.40075)|null|
|**2026-10-29**|**RAIBO-Wagon: Real-Time Navigation System for a Legged Robot Towing a Wagon**|Insung Yang et.al.|[2610.39267](http://arxiv.org/abs/2610.39267)|null|
|**2026-10-22**|**Revisiting Distribution Matching for State-to-Vision Policy Distillation in Laparoscopic Robotic Manipulation**|Mingyu Sheng et.al.|[2610.31010](http://arxiv.org/abs/2610.31010)|null|
|**2026-10-15**|**MOSS: Mode-Oriented Source Shaping for Robot Flow Matching Policies**|Zirun Ma et.al.|[2610.22193](http://arxiv.org/abs/2610.22193)|null|
|**2026-10-15**|**Trajectory-based Diffusion from One-shot Human Video for Generalizable Manipulation**|Guoping Pan et.al.|[2610.21792](http://arxiv.org/abs/2610.21792)|null|
|**2026-10-11**|**$Δ$ Flow Matching for Robot Foundation Models**|Kuangji Zuo et.al.|[2610.15794](http://arxiv.org/abs/2610.15794)|null|
|**2026-10-11**|**SurgiCLAW: An Interpretable Atomic-Skill Agent for Precision Robotic Micromanipulation**|Angen Ye et.al.|[2610.15766](http://arxiv.org/abs/2610.15766)|null|
|**2026-10-11**|**Vision-Predictor-Action: Towards Efficient Embodied AI via Neuro-Symbolic JEPA Predictors**|Yeonseok Lee et.al.|[2610.15556](http://arxiv.org/abs/2610.15556)|null|
|**2026-10-07**|**RoboPrompt: Intuitive Robot Policy Steering with Sparse Human Input**|Yanwen Zou et.al.|[2610.10534](http://arxiv.org/abs/2610.10534)|null|
|**2026-10-01**|**Robot Learning on Discrete Surfaces: Theory and Applications**|Matteo Dalle Vedove et.al.|[2610.01910](http://arxiv.org/abs/2610.01910)|null|
|**2026-09-25**|**Enabling a Unified Cross-Domain Representation for Two-Finger Gripper Manipulation via Interaction-Centric Modeling**|Guanlin Li et.al.|[2609.31207](http://arxiv.org/abs/2609.31207)|null|
|**2026-09-25**|**Impedance Cloning: Learning Equilibrium Point Parameters for Contact-Rich Manipulation**|Hayato Takahashi et.al.|[2609.30842](http://arxiv.org/abs/2609.30842)|null|
|**2026-09-25**|**RoboMonitor: Label-Efficient Runtime Monitoring of Robot Task Execution via Predictive Representation Learning**|Abhiroop Ajith et.al.|[2609.30715](http://arxiv.org/abs/2609.30715)|null|
|**2026-09-25**|**Can a Robot Read Braille? - Learning to Adapt Contact via Imitation Learning for Tactile Braille Recognition**|Xi Chen et.al.|[2609.30676](http://arxiv.org/abs/2609.30676)|null|
|**2026-09-24**|**Res-HIL: Human-Guided Residual Reinforcement Learning for Sample-Efficient Dexterous Manipulation**|Mariia Iavorskaia et.al.|[2609.30023](http://arxiv.org/abs/2609.30023)|null|
|**2026-09-24**|**MorphIK: Morphology-Conditioned Neural Inverse Kinematics for Unknown Robots**|Lennart Clasmeier et.al.|[2609.29908](http://arxiv.org/abs/2609.29908)|null|
|**2026-09-24**|**Self-Supervised Anchoring of Fingertip Sensing to Proprioception and Proactive Actions for Robot Imitation Learning**|Tomohiro Motoda et.al.|[2609.29822](http://arxiv.org/abs/2609.29822)|null|
|**2026-09-24**|**PolyUMI: Accessible Visual-Tactile-Audio Data Collection for Object Inference and Manipulation**|Conor W. Hayes et.al.|[2609.29760](http://arxiv.org/abs/2609.29760)|null|
|**2026-09-23**|**AnchorReasoning: A Visual Grounding and Causal Reasoning Dataset in Long-Tail Autonomous Driving Scenarios**|Zhipeng Bao et.al.|[2609.28366](http://arxiv.org/abs/2609.28366)|null|
|**2026-09-23**|**Distillation for Efficient Multitask Manipulation Policies via Conditional Flow Matching**|Shreya Deshmukh et.al.|[2609.28107](http://arxiv.org/abs/2609.28107)|null|
|**2026-09-22**|**Imperfection for Precision: Upcycling Imperfect Data for High-Precision Robotic Manipulation**|Hao Wei et.al.|[2609.26672](http://arxiv.org/abs/2609.26672)|null|
|**2026-09-22**|**ForeDrive: Foresight-Guided End-to-End Autonomous Driving with a Planning-Relevant Latent World Model**|Sinuo Wang et.al.|[2609.26299](http://arxiv.org/abs/2609.26299)|null|
|**2026-09-22**|**History-Conditioned Flow Matching for Probabilistic Dynamics of Tendon-Driven Continuum Robots**|Hang Yang et.al.|[2609.25658](http://arxiv.org/abs/2609.25658)|null|
|**2026-09-22**|**MachEmbodied-U0: Unified Understanding and Generation Model for Embodied Intelligence**|Haoran Wen et.al.|[2609.25627](http://arxiv.org/abs/2609.25627)|null|
|**2026-09-22**|**From Instrument-Mounted Demonstrations to In-Vivo Execution: Learning Bimanual Laparoscopic Appendectomy Without Robot-Collected Demonstrations**|Dongho Yee et.al.|[2609.25625](http://arxiv.org/abs/2609.25625)|null|
|**2026-09-22**|**RoboMP-DINOv2: Prompts, Not Filters for Robust Robot Manipulation**|Han Qi et.al.|[2609.25506](http://arxiv.org/abs/2609.25506)|null|
|**2026-09-18**|**MAAP: Multi-Agent Active Perception for Collaborative Manipulation**|Bruno N. Y. Chen et.al.|[2609.21929](http://arxiv.org/abs/2609.21929)|null|
|**2026-09-18**|**From Pretraining to Proficiency: Real-World Subtask RL for Long-Horizon Manipulation with Minimal Human Intervention**|Sichang Su et.al.|[2609.21788](http://arxiv.org/abs/2609.21788)|null|
|**2026-09-18**|**Towards Fine-Grained Object Manipulation: SAM3-Guided Visuomotor Policy with Persistent Memory Learning and Focused Visual Conditioning**|Haolong Meng et.al.|[2609.21621](http://arxiv.org/abs/2609.21621)|null|
|**2026-09-18**|**Robotic Multiphase Interaction: Manipulating Coupled Liquid and Solid Dynamics with a World Model**|Yixuan Feng et.al.|[2609.21448](http://arxiv.org/abs/2609.21448)|null|
|**2026-09-18**|**Stabilizing Trajectory Outputs in End-to-End Autonomous Driving via SC-IMM Based Teacher Signals**|Siewoo Kim et.al.|[2609.21404](http://arxiv.org/abs/2609.21404)|null|
|**2026-09-17**|**StageGuard: Learning Stage Transitions for Long-Horizon Robot Tasks via Agentic Distillation**|Jinbang Huang et.al.|[2609.20791](http://arxiv.org/abs/2609.20791)|null|
|**2026-09-17**|**Agile-WAM: An Agile Tactile World Action Model for Contact-Rich Robot Control**|Hanchu Zhou et.al.|[2609.20761](http://arxiv.org/abs/2609.20761)|null|
|**2026-09-17**|**HIL-UMI: Bringing Human-in-the-Loop Post-Training of Vision-Language-Action Models to Universal Manipulation Interface**|Zimu Han et.al.|[2609.20659](http://arxiv.org/abs/2609.20659)|null|
|**2026-09-17**|**TraceFlow: Guiding Frozen Flow-Matching Robot Policies with Success and Failure Traces**|Jiaxuan Zhang et.al.|[2609.20646](http://arxiv.org/abs/2609.20646)|null|
|**2026-09-17**|**Towards High-DoF Dexterous Manipulation through VLA Post-Training**|Junlei Zhu et.al.|[2609.19666](http://arxiv.org/abs/2609.19666)|null|
|**2026-09-17**|**ReShoot: Generative Visual Domain Randomization of Recorded Robot Demonstrations for Visuomotor Policy Learning**|Chiyoung Kim et.al.|[2609.19661](http://arxiv.org/abs/2609.19661)|null|
|**2026-09-16**|**Learning Holistic Whole-Body Loco-Manipulation with a Bipedal Mobile Manipulator**|Zhongyu Chen et.al.|[2609.18930](http://arxiv.org/abs/2609.18930)|null|
|**2026-09-16**|**WetRobo: A Reproducible Robot Kit for Coding Agents in Biological Laboratories**|Yuna Oikawa et.al.|[2609.18435](http://arxiv.org/abs/2609.18435)|null|
|**2026-09-15**|**Dissecting Motion-Prior Regularization for Data-Scarce Robotic Insertion**|Ning Hu et.al.|[2609.17484](http://arxiv.org/abs/2609.17484)|null|
|**2026-09-15**|**SAVLA: Symmetry-Aware Vision-Language-Action Models for Robotic Manipulation**|Junle Li et.al.|[2609.16641](http://arxiv.org/abs/2609.16641)|null|
|**2026-09-09**|**MotionCanvas: Learning Implicit Motion Planning from Composable Kinematic Cues**|Zeyu Ling et.al.|[2609.10457](http://arxiv.org/abs/2609.10457)|null|
|**2026-09-04**|**Towards Neuro-Symbolic Procedural Reasoning for Long-Horizon Vision-Language-Action Manipulation**|Vivek Chavan et.al.|[2609.05369](http://arxiv.org/abs/2609.05369)|null|
|**2026-09-04**|**HaptiNet: Networked Haptic Robots Enable Physical Co-presence in Geographically-Unconstrained Rehabilitation**|Chenyang Sun et.al.|[2609.04799](http://arxiv.org/abs/2609.04799)|null|
|**2026-09-04**|**Dressing in Motion: A Human Motion-Aware Diffusion Policy for Robot-Assisted Dressing**|Haoxiang Sun et.al.|[2609.04759](http://arxiv.org/abs/2609.04759)|null|
|**2026-09-03**|**A Low-Cost, Open Platform for End-to-End Autonomous Driving on a Miniature Ackermann Vehicle**|Gustavo Claudio Karl Couto et.al.|[2609.04147](http://arxiv.org/abs/2609.04147)|null|
|**2026-09-03**|**MINERVA: How Small Can a Manipulation Policy Be and Still Solve LIBERO?**|Kohei Sendai et.al.|[2609.03715](http://arxiv.org/abs/2609.03715)|null|
|**2026-09-01**|**Facet-0: A Robotic Foundation Model for Contact-Rich Precise Manipulation**|Haoyuan Deng et.al.|[2609.01596](http://arxiv.org/abs/2609.01596)|null|
|**2026-09-01**|**Does Imitation Learning Preserve Temporal Robustness in Dexterous Manipulation? An Expert-Learner Comparison Across Task Execution Speeds**|Clinton Enwerem et.al.|[2609.01453](http://arxiv.org/abs/2609.01453)|null|
|**2026-08-30**|**AcrossWAM1.0:A Modular Latent World-Action Stack for Compact Robot Policies**|Yafei Zhang et.al.|[2608.29937](http://arxiv.org/abs/2608.29937)|null|
|**2026-08-30**|**Self-Aware Active Learning Enables Continual Improvement in Autonomous Driving**|Dong Hu et.al.|[2608.29772](http://arxiv.org/abs/2608.29772)|null|
|**2026-08-27**|**Diffusion Policies for Short-Horizon Planning in Robot Crowd Navigation**|Wendong Li et.al.|[2608.27158](http://arxiv.org/abs/2608.27158)|null|
|**2026-08-26**|**$R^3$ : Training Robots to Reason in Natural Language via Reinforcement Learning**|Lehong Wu et.al.|[2608.26053](http://arxiv.org/abs/2608.26053)|null|
|**2026-08-26**|**VISTA: Visually Inferred Spatial ConTact Attention for Contact-Rich Manipulation**|Jiayi Chen et.al.|[2608.25872](http://arxiv.org/abs/2608.25872)|null|
|**2026-08-24**|**MomADv2: Reliable Temporal Memory for End-to-End Autonomous Driving**|Ziying Song et.al.|[2608.23405](http://arxiv.org/abs/2608.23405)|null|
|**2026-08-24**|**Triplet2Track: A Hierarchical System with Object-Centric Representations for Reliable Long-Horizon Manipulation**|Jianxiang Liu et.al.|[2608.22800](http://arxiv.org/abs/2608.22800)|null|
|**2026-08-23**|**WorldToken: Time-First Sequence Modeling for Robotic Imitation Learning**|Chunkai Yang et.al.|[2608.22591](http://arxiv.org/abs/2608.22591)|null|
|**2026-08-21**|**WA-JEPA: Rethinking the Video JEPA Paradigm for World-Action Modeling in Autonomous Driving**|Xinlin Wang et.al.|[2608.20974](http://arxiv.org/abs/2608.20974)|null|
|**2026-08-21**|**Rethinking Demonstration Unlearning in Imitation Learning for Robotics**|Jiazhuo Li et.al.|[2608.20784](http://arxiv.org/abs/2608.20784)|null|
|**2026-08-21**|**ForeTime-VLA: Causal Future-Token Distillation from a World Action Model for Conveyor-Belt Manipulation**|Siyuan Ma et.al.|[2608.20735](http://arxiv.org/abs/2608.20735)|null|
|**2026-08-20**|**RoMAN-Flow: Taming Autoregressive Normalizing Flows for Offline Reinforcement Learning in Robotic Manipulation**|Shaoxuan Wang et.al.|[2608.20208](http://arxiv.org/abs/2608.20208)|null|
|**2026-08-20**|**Planning-Oriented End-to-End Autonomous Driving: Architectures, Evaluation, and Emerging Paradigms**|Yanchen Guan et.al.|[2608.20111](http://arxiv.org/abs/2608.20111)|null|
|**2026-08-19**|**SoftVTBench: A Deformation-Aware Visuo-Tactile Dataset and Benchmark for Deformable-Object Manipulation**|Bowen Jing et.al.|[2608.18701](http://arxiv.org/abs/2608.18701)|null|
|**2026-08-19**|**HarvestPoint-ACT: Explicit Target Selection and Harvest-Point Conditioning for Robotic Fruit Harvesting under Occlusion**|Hanying Hu et.al.|[2608.18446](http://arxiv.org/abs/2608.18446)|null|
|**2026-08-18**|**Revisiting the "Push-T" Robot Manipulation Task with Agentic Robotics**|Shuangyu Xie et.al.|[2608.18227](http://arxiv.org/abs/2608.18227)|null|
|**2026-08-18**|**ORPA: Online Residual Policy Adaptation for Robot Manipulation Control with Human Feedback**|Muhammad A. Muttaqien et.al.|[2608.17323](http://arxiv.org/abs/2608.17323)|null|
|**2026-08-18**|**Robust Brachiation on a Life-Sized Dual-Arm Robot Using Waypoint-Guided Reinforcement Learning**|Ayumu Iwata et.al.|[2608.17320](http://arxiv.org/abs/2608.17320)|null|
|**2026-08-17**|**FetchMan: Learning Visual Humanoid Loco-Manipulation Policies from Simulated Experiences**|Omar Rayyan et.al.|[2608.17027](http://arxiv.org/abs/2608.17027)|null|
|**2026-08-17**|**HAF: Adapting Generalist VLAs to Humanoid Whole-Body Loco-manipulation via Hierarchical Action Flow and Spectral Latent RL**|Langzhe Gu et.al.|[2608.16837](http://arxiv.org/abs/2608.16837)|null|
|**2026-08-17**|**SurgVIL: Scaling Surgical Robot Imitation Learning with Open-source Surgical Videos**|Xinhao Chen et.al.|[2608.16058](http://arxiv.org/abs/2608.16058)|null|
|**2026-08-14**|**PILOT: Privileged Imitation Learning for End-to-End Motion Planning of Autonomous UAVs under Partial Observability**|Qingrui Zhang et.al.|[2608.14082](http://arxiv.org/abs/2608.14082)|null|
|**2026-08-13**|**FlashDrive: Flash Vision-Language-Action Inference for Autonomous Driving**|Zekai Li et.al.|[2608.12932](http://arxiv.org/abs/2608.12932)|null|
|**2026-08-06**|**$ω$ -0: A Latent Predictive World Action Model for Concurrent Humanoid Loco-Manipulation**|Zhe Li et.al.|[2608.06375](http://arxiv.org/abs/2608.06375)|null|
|**2026-08-06**|**VIDP: Variable Impedance Diffusion Policy for Compliant Robot Manipulation from Diverse Demonstrations**|Hisham Khalil et.al.|[2608.06210](http://arxiv.org/abs/2608.06210)|null|
|**2026-08-06**|**SkillMemo: Expert-guided Skill Memory Framework for Compositional Embodied Manipulation**|Changyuan Wang et.al.|[2608.05970](http://arxiv.org/abs/2608.05970)|null|
|**2026-08-04**|**PFM-HR: Pose Flow Matching for Humanoid Robots**|Yukang Gao et.al.|[2608.03227](http://arxiv.org/abs/2608.03227)|null|
|**2026-08-02**|**WAM-Diff2: Hierarchical AR-to-Diffusion Distillation for Highly Efficient Autonomous Driving VLA**|Zhihao Zhu et.al.|[2608.01035](http://arxiv.org/abs/2608.01035)|null|
|**2026-08-02**|**RL Bootstrapping of OpenVLA-OFT for a Novel Robot Embodiment**|Damir Nurtdinov et.al.|[2608.01013](http://arxiv.org/abs/2608.01013)|null|
|**2026-08-01**|**Push-Wiper: Toward General-Purpose Robotic Cleaning across Varied Stains and Surfaces with Segmented Pushing Trajectories**|Renhao Lu et.al.|[2608.00730](http://arxiv.org/abs/2608.00730)|null|
|**2026-08-01**|**From Failures to Supervision: DynamicEnvPlan for Robust Long-Horizon Embodied Planning**|Hao Yuan et.al.|[2608.00613](http://arxiv.org/abs/2608.00613)|null|
|**2026-07-31**|**STAGE: STyle-controllable Action GEneration for personalized autonomous driving**|Zihao Liu et.al.|[2607.29517](http://arxiv.org/abs/2607.29517)|null|
|**2026-07-31**|**Temporal Policy: History-Initialized Action Generation for Robotic Learning from Demonstration**|Dylan Miller et.al.|[2607.29482](http://arxiv.org/abs/2607.29482)|null|
|**2026-07-31**|**BWM: A Low-Cost High-Fidelity World Simulator for Robot Learning**|BWM Team et.al.|[2607.29302](http://arxiv.org/abs/2607.29302)|null|
|**2026-07-31**|**TRACT: Temporally Routed Action Chunks with Chronological Phase Authority for Contact-Rich Manipulation**|Jiahao Liu et.al.|[2607.29285](http://arxiv.org/abs/2607.29285)|null|
|**2026-07-31**|**CLIFT: Turning Gemini Robotics On-Device into Humanoid Specialists via Non-Invasive Closed-Loop Iterative Fine-Tuning**|Yuxin Chen et.al.|[2607.29172](http://arxiv.org/abs/2607.29172)|null|
|**2026-07-31**|**Outcome-Guided Distillation: A Teacher-Student Framework to Advance VLM Reasoning in Autonomous Driving**|Zeyu Dong et.al.|[2607.29052](http://arxiv.org/abs/2607.29052)|null|
|**2026-07-30**|**ACE-Data-0: Human-Centric Ambient Capture as Embodied Data Engine**|Yukang Cao et.al.|[2607.28625](http://arxiv.org/abs/2607.28625)|null|
|**2026-07-30**|**FA-RDP: A Frequency-Adaptive Reactive Diffusion Policy for Contact-Rich Manipulation**|Lifeng Zhuo et.al.|[2607.28596](http://arxiv.org/abs/2607.28596)|null|
|**2026-07-29**|**Failure Detection for Surgical Robot Imitation Policies via Flow-Matching World Modeling**|Zhefeng Huang et.al.|[2607.27511](http://arxiv.org/abs/2607.27511)|null|
|**2026-07-28**|**MoMo: Dial Motion Mode in Robot Manipulation with Spatiotemporal Action Tokenization**|Yuhan Hu et.al.|[2607.26315](http://arxiv.org/abs/2607.26315)|null|
|**2026-07-28**|**S2A2: Audio-Visual Imitation Learning for Manipulation Tasks Using Acoustic Spatial Information**|Kaneyoshi Hiratsuka et.al.|[2607.26047](http://arxiv.org/abs/2607.26047)|null|
|**2026-07-28**|**Tri-Manual Visuomotor Imitation Learning of Robot Policies**|James Zhao et.al.|[2607.25731](http://arxiv.org/abs/2607.25731)|null|
|**2026-07-23**|**GuidedAttention: Interpretable and Correctable Visual Attention for OOD-Robust Robot Manipulation via Imitation Learning**|Masaki Murooka et.al.|[2607.21049](http://arxiv.org/abs/2607.21049)|null|
|**2026-07-22**|**PerceptDrive: Perception Prior World-Action Modeling with Adaptive Expert Routing for End-to-End Autonomous Driving**|Yushan Liu et.al.|[2607.20175](http://arxiv.org/abs/2607.20175)|null|
|**2026-07-22**|**Diffusion ReRoll: Revisable Denoising for Robotic Sequential Prediction**|Seonsoo Kim et.al.|[2607.19919](http://arxiv.org/abs/2607.19919)|null|
|**2026-07-20**|**MEVION: Low-Cost Open-Source Data Collection System for Powerful and High-Speed Dual-Arm Manipulation**|Kento Kawaharazuka et.al.|[2607.17970](http://arxiv.org/abs/2607.17970)|null|
|**2026-07-17**|**Dynamics-Aware Meta-Imitation for Generalization to Unseen Robotic Manipulation**|Zhenduo Shang et.al.|[2607.15880](http://arxiv.org/abs/2607.15880)|null|
|**2026-07-16**|**WorkDrive: Roadwork Chain of Causation for Autonomous Driving**|Tianyi Jiang et.al.|[2607.14727](http://arxiv.org/abs/2607.14727)|null|
|**2026-07-16**|**BridgeFlow: Fast and Robust SE(2)-Equivariant Motion Planning with Flow Matching**|Xinzhe Zhou et.al.|[2607.14725](http://arxiv.org/abs/2607.14725)|null|
|**2026-07-13**|**Mixture of Frames Policy: Multi-Frame Action Denoising for Bimanual Mobile Manipulation**|Dian Wang et.al.|[2607.11884](http://arxiv.org/abs/2607.11884)|null|
|**2026-07-13**|**Pix2Act: Image-Space Manipulation Policies with Equivariant Augmentation**|Haojie Huang et.al.|[2607.11167](http://arxiv.org/abs/2607.11167)|null|
|**2026-07-09**|**FlowDAgger: Human-in-the-Loop Adaptation of Generative Robot Policies in Latent Space**|Michael Murray et.al.|[2607.08877](http://arxiv.org/abs/2607.08877)|null|
|**2026-07-09**|**DexVerse: A Modular Benchmark for Multi-Task, Multi-Embodiment Dexterous Manipulation**|Yunchao Yao et.al.|[2607.08751](http://arxiv.org/abs/2607.08751)|null|
|**2026-07-10**|**FabriVLA: A Lightweight Vision-Language-Action Model for Precise Multi-Task Manipulation**|Shiyuan Yang et.al.|[2607.08575](http://arxiv.org/abs/2607.08575)|null|
|**2026-07-08**|**Feedback Manipulation Regularization: Enabling Offline Agent Alignment for Imitation Learning**|Benjamin Poole et.al.|[2607.07859](http://arxiv.org/abs/2607.07859)|null|
|**2026-07-08**|**Shift & Drift: A Zero-Shot Benchmark for Generalizable and Robust Autonomous Driving Motion Planning**|Alessandro Canevaro et.al.|[2607.07844](http://arxiv.org/abs/2607.07844)|null|
|**2026-07-07**|**LAMP: Latent Motion Prior-Guided Real-World Learning for Dexterous Hand Manipulation**|Xinye Yang et.al.|[2607.06323](http://arxiv.org/abs/2607.06323)|null|
|**2026-07-06**|**Cortex: A Bidirectionally Aligned Embodied Agent Framework for Long-horizon Manipulation**|Jiaqi Peng et.al.|[2607.05377](http://arxiv.org/abs/2607.05377)|null|
|**2026-07-06**|**KAM-WM: Kinematic Affordance Maps from Latent World Models for Robot Manipulation**|Xinyu Shao et.al.|[2607.04652](http://arxiv.org/abs/2607.04652)|null|
|**2026-07-02**|**VT-WAM: Visual-Tactile World Action Model for Contact-Rich Manipulation**|Shuai Tian et.al.|[2607.02503](http://arxiv.org/abs/2607.02503)|null|
|**2026-07-02**|**EAGLE-360: Embodied Active Global-to-Local Exploration in 360 $^\circ$**|Jingtao Xu et.al.|[2607.02479](http://arxiv.org/abs/2607.02479)|null|
|**2026-07-02**|**WorldSample: Closed-loop Real-robot RL with World Modelling**|Yuquan Xue et.al.|[2607.02431](http://arxiv.org/abs/2607.02431)|null|
|**2026-07-02**|**One Demonstration Is Enough for Real-World Robotic Reinforcement Learning**|Yuwan Liu et.al.|[2607.01651](http://arxiv.org/abs/2607.01651)|null|
|**2026-06-30**|**ELMP: Efficient Learning for Motion Planning via Analytical Policy Gradients**|Yixiao Li et.al.|[2607.00215](http://arxiv.org/abs/2607.00215)|null|
|**2026-06-30**|**DVG-WM: Disentangled Video Generation Enables Efficient Embodied World Model for Robotic Manipulation**|Ziyu Shan et.al.|[2606.32028](http://arxiv.org/abs/2606.32028)|null|
|**2026-06-30**|**OopsieVerse: A Safety Benchmark with Damage-Aware Simulation for Robot Manipulation**|Arnav Balaji et.al.|[2606.31993](http://arxiv.org/abs/2606.31993)|null|
|**2026-06-30**|**RoboTacDex: A Dexterous Visual-Tactile-Action Dataset for Humanoid Manipulation**|Xinyi Wang et.al.|[2606.31836](http://arxiv.org/abs/2606.31836)|null|
|**2026-06-30**|**Reinforcement Learning-Based Control for an Inline Skating Humanoid Robot**|Ethan Marot et.al.|[2606.31807](http://arxiv.org/abs/2606.31807)|null|
|**2026-06-29**|**OpenSPM: An Environment-Transferable Robotic Key Spatial Pose Memory and Closed-Loop High-Frequency Flow-Matching Action Generation Model**|Iok Tong Lei et.al.|[2606.29936](http://arxiv.org/abs/2606.29936)|null|
|**2026-06-28**|**CORE: Common Outcome Regularities from Action-Free Visual Demonstrations for Robot Manipulation**|Juyi Sheng et.al.|[2606.29517](http://arxiv.org/abs/2606.29517)|null|
|**2026-06-26**|**LLawCo: Learning Laws of Cooperation for Modeling Embodied Multi-Agent Behavior**|Qinhong Zhou et.al.|[2606.28182](http://arxiv.org/abs/2606.28182)|null|
|**2026-06-25**|**Bridging Handheld and Teleoperated Supervision for Contact-Rich Manipulation via State-Gated Experts**|Vidullan Surendran et.al.|[2606.26603](http://arxiv.org/abs/2606.26603)|null|
|**2026-06-24**|**Learning Action Priors for Cross-embodiment Robot Manipulation**|Dong Jing et.al.|[2606.26095](http://arxiv.org/abs/2606.26095)|null|
|**2026-06-24**|**Stage-Aware and Roughness-Constrained Diffusion Policy for Multi-Stage Robotic Polishing**|Shuai Ke et.al.|[2606.25754](http://arxiv.org/abs/2606.25754)|null|
|**2026-06-24**|**One Body, Two Minds: Variable Autonomy Approach for a Co-embodied Robotic Hand**|Piotr Koczy et.al.|[2606.25575](http://arxiv.org/abs/2606.25575)|null|
|**2026-06-24**|**ASSCG: Just-Right Gating over Chattering for Fast-Slow LLM Planning in Autonomous Driving**|Sining Ang et.al.|[2606.25509](http://arxiv.org/abs/2606.25509)|null|
|**2026-06-23**|**Beyond Monotonic Progress: Retry-Supervised Value Learning for Robot Imitation**|Xinyao Qin et.al.|[2606.24633](http://arxiv.org/abs/2606.24633)|null|
|**2026-06-23**|**RE4: Transformation-aware Imitation of Object Interactions Using Manipulation Modes**|Arsh Chawla et.al.|[2606.24403](http://arxiv.org/abs/2606.24403)|null|
|**2026-06-21**|**ARP: Enhancing Quantized Skill Abstractions via Visual Alignment and Iterative Refinement for Robotic Manipulation**|Yuntian Wang et.al.|[2606.22480](http://arxiv.org/abs/2606.22480)|null|
|**2026-06-21**|**Do Rigid-Body Simulators Dream of Soft Robots? Learning Contact-Rich Manipulation for Tendon-Driven Continuum Robots**|Chengnan Shentu et.al.|[2606.22397](http://arxiv.org/abs/2606.22397)|null|
|**2026-06-21**|**FlowDPG: Deterministic Policy Gradient on Flow Matching Policies for Real-World Manipulation**|Kexin Shi et.al.|[2606.22303](http://arxiv.org/abs/2606.22303)|null|
|**2026-06-20**|**CoRDE: Concept-Prior Routed Diffusion Experts for Structural Generalization in Robot Manipulation**|Haidong Huang et.al.|[2606.21935](http://arxiv.org/abs/2606.21935)|null|
|**2026-06-18**|**CoLI: A Reproducible Platform for Continuum Robot Learning via Monolithic 3D Printing and Isomorphic Teleoperation**|Ziyuan Tang et.al.|[2606.20389](http://arxiv.org/abs/2606.20389)|null|
|**2026-06-18**|**Frequency-Aware Flow Matching for Continuous and Consistent Robotic Action Generation**|Jianing Guo et.al.|[2606.20135](http://arxiv.org/abs/2606.20135)|null|
|**2026-06-18**|**Co-policy: Responsive Human-Robot Co-Creation for Musical Performances**|Xuetao Li et.al.|[2606.19914](http://arxiv.org/abs/2606.19914)|null|
|**2026-06-17**|**Invertible Neural Network Adapter for One-Step Flow Matching in Robot Manipulation**|Yu Zhang et.al.|[2606.19194](http://arxiv.org/abs/2606.19194)|null|
|**2026-06-16**|**WireCraft: A Simulation Benchmark for Industrial DLO Manipulation**|Chongyu Zhu et.al.|[2606.18097](http://arxiv.org/abs/2606.18097)|null|
|**2026-06-16**|**LAGO Policy: Latency-Aware Asynchronous Diffusion Policies with Goal-Directed Collision-Free Planning for Smooth Manipulation**|Guowei Shi et.al.|[2606.17982](http://arxiv.org/abs/2606.17982)|null|
|**2026-06-16**|**When Robots Sleep: Offline Skill Consolidation for Shared-Policy Robot Learning**|Nethmi Jayasinghe et.al.|[2606.17493](http://arxiv.org/abs/2606.17493)|null|
|**2026-06-15**|**Steering Generative Reinforcement Learning into Stable Robotic Controller**|Yixuan Wang et.al.|[2606.16572](http://arxiv.org/abs/2606.16572)|null|
|**2026-06-15**|**APEX: Adaptive Policy Execution for Precise Manipulation**|Mengfei Zhao et.al.|[2606.16504](http://arxiv.org/abs/2606.16504)|null|
|**2026-06-12**|**Spatially Conditioned Diffusion Policy: Learning Precise and Robust Manipulation with a Single RGB Camera**|Seoyoon Kim et.al.|[2606.14535](http://arxiv.org/abs/2606.14535)|null|
|**2026-06-12**|**Kine2Go: Kinematic dataset for the Unitree Go2 robot with diverse gaits and motions**|Władysław Pałucki et.al.|[2606.14433](http://arxiv.org/abs/2606.14433)|null|
|**2026-06-12**|**Hy-Embodied-0.5-VLA: From Vision-Language-Action Models to a Real-World Robot Learning Stack**|He Zhang et.al.|[2606.14409](http://arxiv.org/abs/2606.14409)|null|
|**2026-06-12**|**Improving Robotic Generalist Policies via Flow Reversal Steering**|Andy Tang et.al.|[2606.13675](http://arxiv.org/abs/2606.13675)|null|
|**2026-06-11**|**$\texttt{WEAVER}$ , Better, Faster, Longer: An Effective World Model for Robotic Manipulation**|Arnav Kumar Jain et.al.|[2606.13672](http://arxiv.org/abs/2606.13672)|null|
|**2026-06-11**|**AIR-VLA+: Decoupling Movement and Manipulation via Cascaded Dual-Action Decoders with Asymmetric MoE for Aerial Robots**|Jianli Sun et.al.|[2606.12859](http://arxiv.org/abs/2606.12859)|null|
|**2026-06-10**|**Ambient Diffusion Policy: Imitation Learning from Suboptimal Data in Robotics**|Adam Wei et.al.|[2606.12365](http://arxiv.org/abs/2606.12365)|null|
|**2026-06-10**|**DuoBench: A Reproducible Benchmark for Bimanual Manipulation in Simulation and the Real World**|Tobias Jülg et.al.|[2606.11901](http://arxiv.org/abs/2606.11901)|null|
|**2026-06-10**|**Critic Architecture Matters: Dual vs. Unified Critics for Humanoid Loco-Manipulation**|Mehmet Turan Yardımcı et.al.|[2606.11891](http://arxiv.org/abs/2606.11891)|null|
|**2026-06-09**|**TacForeSight: Force-Guided Tactile World Model for Contact-Rich Manipulation**|Yujie Zang et.al.|[2606.11184](http://arxiv.org/abs/2606.11184)|null|
|**2026-06-09**|**IMPACT: Learning Internal-Model Predictive Control for Forceful Robotic Manipulation**|Jiawei Gao et.al.|[2606.10818](http://arxiv.org/abs/2606.10818)|null|
|**2026-06-09**|**Test-time Adversarial Takeover: A Real-time Hijacking Interface against Robotic Diffusion Policies**|Zi Yin et.al.|[2606.10371](http://arxiv.org/abs/2606.10371)|null|
|**2026-06-05**|**Spline Policy: A Structured Representation for Robot Policies**|Mengze Tian et.al.|[2606.07386](http://arxiv.org/abs/2606.07386)|null|
|**2026-06-05**|**ActionMap: Robot Policy Learning via Voxel Action Heatmap**|Pei Yang et.al.|[2606.06904](http://arxiv.org/abs/2606.06904)|null|
|**2026-06-04**|**Multi-Resolution Tactile Imitation Learning for Contact-Rich Robotic Manipulation**|Rickmer Krohn et.al.|[2606.06281](http://arxiv.org/abs/2606.06281)|null|
|**2026-06-04**|**L-SDPPO: Policy Optimization of Spiking Diffusion Policy for Intra-vehicular Robotic Manipulation**|Liwen Zhang et.al.|[2606.06049](http://arxiv.org/abs/2606.06049)|null|
|**2026-06-04**|**Towards a Data Flywheel for Embodied Intelligence in Logistics**|Anlan Yu et.al.|[2606.05960](http://arxiv.org/abs/2606.05960)|null|
|**2026-06-01**|**Co-training with Ego-centric Video and Demonstration for Robot Navigation Task**|Shoya Kuno et.al.|[2606.01951](http://arxiv.org/abs/2606.01951)|null|
|**2026-05-31**|**Expanding Spatial and Temporal Context for Robotic Imitation Learning With Scene Graphs**|Jianing Qian et.al.|[2606.01072](http://arxiv.org/abs/2606.01072)|null|
|**2026-05-30**|**DriveAnchor: Progressive Anchor-based Flow Learning for Autonomous Driving Planning**|Limin Yan et.al.|[2606.00519](http://arxiv.org/abs/2606.00519)|null|
|**2026-05-29**|**Surface Constraint Policy for Learning Surface-Constrained and Dynamically Feasible Robot Skills**|Shuai Ke et.al.|[2605.31321](http://arxiv.org/abs/2605.31321)|null|
|**2026-05-29**|**DeMaVLA: A Vision-Language-Action Foundation Model for Generalizable Deformable Manipulation**|Taiyi Su et.al.|[2605.31286](http://arxiv.org/abs/2605.31286)|null|
|**2026-05-27**|**Imitation Learning for Robot Assistance in Open Surgery: A Multi-Policy Evaluation on Suture Following**|Xucheng Wang et.al.|[2605.28736](http://arxiv.org/abs/2605.28736)|null|
|**2026-05-27**|**DriveWAM: Video Generative Priors Enable Scalable World-Action Modeling for Autonomous Driving**|Chen Shi et.al.|[2605.28544](http://arxiv.org/abs/2605.28544)|null|
|**2026-05-27**|**ProgVLA: Progress-Aware Robot Manipulation Skill Learning**|Seungsu Kim et.al.|[2605.28231](http://arxiv.org/abs/2605.28231)|null|
|**2026-05-26**|**TPS-Drive: Task-Guided Representation Purification for VLM-based Autonomous Driving**|Jiaxiang Li et.al.|[2605.27038](http://arxiv.org/abs/2605.27038)|null|
|**2026-05-22**|**Semantically Structured Mixture-of-Experts for Compositional Robotic Manipulation**|Chengyu Deng et.al.|[2605.23477](http://arxiv.org/abs/2605.23477)|null|
|**2026-05-21**|**Factored Diffusion Policies:Compositionally Generalized Robot Control with a Single Score Network**|Sayan Mitra et.al.|[2605.22596](http://arxiv.org/abs/2605.22596)|null|
|**2026-05-20**|**Distill to Think, Foresee to Act: Cognitive-Physical Reinforcement Learning for Autonomous Driving**|Yang Wu et.al.|[2605.21139](http://arxiv.org/abs/2605.21139)|null|
|**2026-05-20**|**Mobile UMI: Cross-View Diffusion Policy with Decoupled Kinematics for Mobile Manipulation**|Haoran Huang et.al.|[2605.20894](http://arxiv.org/abs/2605.20894)|null|
|**2026-05-19**|**Beyond Action Residuals: Real-World Robot Policy Steering via Bottleneck Latent Reinforcement Learning**|Dongjie Yu et.al.|[2605.19919](http://arxiv.org/abs/2605.19919)|null|
|**2026-05-19**|**Beyond Imitation: Learning Safe End-to-End Autonomous Driving from Hard Negatives**|Junli Wang et.al.|[2605.19771](http://arxiv.org/abs/2605.19771)|null|
|**2026-05-19**|**SafeAlign-VLA: A Negative-Enhanced Safe Alignment Framework for Risk-Aware Autonomous Driving**|Kefei Tian et.al.|[2605.19524](http://arxiv.org/abs/2605.19524)|null|
|**2026-05-19**|**Neuromorphic Control of a Flapping-Wing Robot on Resource-Constrained Hardware**|Rim El Filali et.al.|[2605.19430](http://arxiv.org/abs/2605.19430)|null|
|**2026-05-17**|**HCLM: A Hierarchical Framework for Cooperative Loco-Manipulation with Dual Quadrupeds**|Qixuan Li et.al.|[2605.17300](http://arxiv.org/abs/2605.17300)|null|
|**2026-05-16**|**SADP: Subgoal-Aware Diffusion Policy for Explainable Robots Learned from Foundation Model Generated Demonstrations**|Site Hu et.al.|[2605.16871](http://arxiv.org/abs/2605.16871)|null|
|**2026-05-14**|**Learning Direct Control Policies with Flow Matching for Autonomous Driving**|Marcello Ceresini et.al.|[2605.14832](http://arxiv.org/abs/2605.14832)|null|
|**2026-05-13**|**MAPLE: Latent Multi-Agent Play for End-to-End Autonomous Driving**|Rajeev Yasarla et.al.|[2605.14201](http://arxiv.org/abs/2605.14201)|null|
|**2026-05-13**|**SID: Sliding into Distribution for Robust Few-Demonstration Manipulation**|Yicheng Ma et.al.|[2605.13428](http://arxiv.org/abs/2605.13428)|null|
|**2026-05-12**|**Morphologically Equivariant Flow Matching for Bimanual Mobile Manipulation**|Max Siebenborn et.al.|[2605.12228](http://arxiv.org/abs/2605.12228)|null|
|**2026-05-11**|**HeteroGenManip: Generalizable Manipulation For Heterogeneous Object Interactions**|Zhenhao Shen et.al.|[2605.10201](http://arxiv.org/abs/2605.10201)|null|
|**2026-05-11**|**Data-Asymmetric Latent Imagination and Reranking for 3D Robotic Imitation Learning**|Lianghao Luo et.al.|[2605.10166](http://arxiv.org/abs/2605.10166)|null|
|**2026-05-11**|**StereoPolicy: Improving Robotic Manipulation Policies via Stereo Perception**|Evans Han et.al.|[2605.09989](http://arxiv.org/abs/2605.09989)|null|
|**2026-05-07**|**OA-WAM: Object-Addressable World Action Model for Robust Robot Manipulation**|Yushan Liu et.al.|[2605.06481](http://arxiv.org/abs/2605.06481)|null|
|**2026-05-01**|**MSACT: Multistage Spatial Alignment for Stable Low-Latency Fine Manipulation**|Xianbo Cai et.al.|[2605.00475](http://arxiv.org/abs/2605.00475)|null|
|**2026-05-01**|**Stereo Multistage Spatial Attention for Real-Time Mobile Manipulation Under Visual Scale Variation and Disturbances**|Xianbo Cai et.al.|[2605.00471](http://arxiv.org/abs/2605.00471)|null|
|**2026-05-01**|**Learning while Deploying: Fleet-Scale Reinforcement Learning for Generalist Robot Policies**|Yi Wang et.al.|[2605.00416](http://arxiv.org/abs/2605.00416)|null|
|**2026-04-28**|**KinDER: A Physical Reasoning Benchmark for Robot Learning and Planning**|Yixuan Huang et.al.|[2604.25788](http://arxiv.org/abs/2604.25788)|null|
|**2026-04-26**|**Tube Diffusion Policy: Reactive Visual-Tactile Policy Learning for Contact-rich Manipulation**|Teng Xue et.al.|[2604.23609](http://arxiv.org/abs/2604.23609)|null|
|**2026-04-23**|**FingerEye: Continuous and Unified Vision-Tactile Sensing for Dexterous Manipulation**|Zhixuan Xu et.al.|[2604.20689](http://arxiv.org/abs/2604.20689)|null|
|**2026-04-22**|**Stability-Driven Motion Generation for Object-Guided Human-Human Co-Manipulation**|Jiahao Xu et.al.|[2604.20336](http://arxiv.org/abs/2604.20336)|null|
|**2026-04-15**|**HiVLA: A Visual-Grounded-Centric Hierarchical Embodied Manipulation System**|Tianshuo Yang et.al.|[2604.14125](http://arxiv.org/abs/2604.14125)|null|
|**2026-04-14**|**Whole-Body Mobile Manipulation using Offline Reinforcement Learning on Sub-optimal Controllers**|Snehal Jauhri et.al.|[2604.12509](http://arxiv.org/abs/2604.12509)|null|
|**2026-04-13**|**AffordSim: A Scalable Data Generator and Benchmark for Affordance-Aware Robotic Manipulation**|Mingyang Li et.al.|[2604.11674](http://arxiv.org/abs/2604.11674)|null|
|**2026-04-12**|**LIDEA: Human-to-Robot Imitation Learning via Implicit Feature Distillation and Explicit Geometry Alignment**|Yifu Xu et.al.|[2604.10677](http://arxiv.org/abs/2604.10677)|null|
|**2026-04-12**|**OmniUMI: Towards Physically Grounded Robot Learning via Human-Aligned Multimodal Interaction**|Shaqi Luo et.al.|[2604.10647](http://arxiv.org/abs/2604.10647)|null|
|**2026-04-12**|**AffordGen: Generating Diverse Demonstrations for Generalizable Object Manipulation with Afford Correspondence**|Jiawei Zhang et.al.|[2604.10579](http://arxiv.org/abs/2604.10579)|null|
|**2026-04-11**|**MoRI: Mixture of RL and IL Experts for Long-Horizon Manipulation Tasks**|Yaohang Xu et.al.|[2604.10165](http://arxiv.org/abs/2604.10165)|null|
|**2026-04-10**|**VAG: Dual-Stream Video-Action Generation for Embodied Data Synthesis**|Xiaolei Lang et.al.|[2604.09330](http://arxiv.org/abs/2604.09330)|null|
|**2026-04-10**|**Learning Vision-Language-Action World Models for Autonomous Driving**|Guoqing Wang et.al.|[2604.09059](http://arxiv.org/abs/2604.09059)|null|
|**2026-04-09**|**Generative Simulation for Policy Learning in Physical Human-Robot Interaction**|Junxiang Wang et.al.|[2604.08664](http://arxiv.org/abs/2604.08664)|null|
|**2026-04-09**|**LAMP: Lift Image-Editing as General 3D Priors for Open-world Manipulation**|Jingjing Wang et.al.|[2604.08475](http://arxiv.org/abs/2604.08475)|null|
|**2026-04-09**|**HiRO-Nav: Hybrid ReasOning Enables Efficient Embodied Navigation**|He Zhao et.al.|[2604.08232](http://arxiv.org/abs/2604.08232)|null|
|**2026-04-09**|**HEX: Humanoid-Aligned Experts for Cross-Embodiment Whole-Body Manipulation**|Shuanghao Bai et.al.|[2604.07993](http://arxiv.org/abs/2604.07993)|null|
|**2026-04-08**|**Flow Motion Policy: Manipulator Motion Planning with Flow Matching Models**|Davood Soleymanzadeh et.al.|[2604.07084](http://arxiv.org/abs/2604.07084)|null|
|**2026-04-08**|**RichMap: A Reachability Map Balancing Precision, Efficiency, and Flexibility for Rich Robot Manipulation Tasks**|Yupu Lu et.al.|[2604.06778](http://arxiv.org/abs/2604.06778)|null|
|**2026-04-04**|**Build on Priors: Vision--Language--Guided Neuro-Symbolic Imitation Learning for Data-Efficient Real-World Robot Manipulation**|Pierrick Lorang et.al.|[2604.03759](http://arxiv.org/abs/2604.03759)|null|
|**2026-04-04**|**Human-Robot Copilot for Data-Efficient Imitation Learning**|Rui Yan et.al.|[2604.03613](http://arxiv.org/abs/2604.03613)|null|
|**2026-04-09**|**Drift-Based Policy Optimization: Native One-Step Policy Learning for Online Robot Control**|Yuxuan Gao et.al.|[2604.03540](http://arxiv.org/abs/2604.03540)|null|
|**2026-04-04**|**Optimizing Neurorobot Policy under Limited Demonstration Data through Preference Regret**|Viet Dung Nguyen et.al.|[2604.03523](http://arxiv.org/abs/2604.03523)|null|
|**2026-04-03**|**A Flow Matching Framework for Soft-Robot Inverse Dynamics**|Hang Yang et.al.|[2604.03006](http://arxiv.org/abs/2604.03006)|null|
|**2026-04-03**|**OMNI-PoseX: A Fast Vision Model for 6D Object Pose Estimation in Embodied Tasks**|Michael Zhang et.al.|[2604.02759](http://arxiv.org/abs/2604.02759)|null|
|**2026-04-03**|**ExploreVLA: Dense World Modeling and Exploration for End-to-End Autonomous Driving**|Zihao Sheng et.al.|[2604.02714](http://arxiv.org/abs/2604.02714)|null|
|**2026-04-02**|**UAV-Track VLA: Embodied Aerial Tracking via Vision-Language-Action Models**|Qiyao Zhang et.al.|[2604.02241](http://arxiv.org/abs/2604.02241)|null|
|**2026-04-02**|**AnchorVLA: Anchored Diffusion for Efficient End-to-End Mobile Manipulation**|Jia Syuen Lim et.al.|[2604.01567](http://arxiv.org/abs/2604.01567)|null|
|**2026-04-01**|**Multi-Camera View Scaling for Data-Efficient Robot Imitation Learning**|Yichen Xie et.al.|[2604.00557](http://arxiv.org/abs/2604.00557)|null|
|**2026-03-31**|**Generalizable Dense Reward for Long-Horizon Robotic Tasks**|Silong Yong et.al.|[2604.00055](http://arxiv.org/abs/2604.00055)|null|
|**2026-03-31**|**HapCompass: A Rotational Haptic Device for Contact-Rich Robotic Teleoperation**|Xiangshan Tan et.al.|[2603.30042](http://arxiv.org/abs/2603.30042)|null|
|**2026-03-31**|**PRISM: A Multi-View Multi-Capability Retail Video Dataset for Embodied Vision-Language Models**|Amirreza Rouhi et.al.|[2603.29281](http://arxiv.org/abs/2603.29281)|null|
|**2026-03-30**|**SOLE-R1: Video-Language Reasoning as the Sole Reward for On-Robot Reinforcement Learning**|Philip Schroeder et.al.|[2603.28730](http://arxiv.org/abs/2603.28730)|null|
|**2026-03-30**|**Active Stereo-Camera Outperforms Multi-Sensor Setup in ACT Imitation Learning for Humanoid Manipulation**|Robin Kühn et.al.|[2603.28422](http://arxiv.org/abs/2603.28422)|null|
|**2026-03-29**|**ProgressVLA: Progress-Guided Diffusion Policy for Vision-Language Robotic Manipulation**|Hongyu Yan et.al.|[2603.27670](http://arxiv.org/abs/2603.27670)|null|
|**2026-03-27**|**UMI-Underwater: Learning Underwater Manipulation without Underwater Teleoperation**|Hao Li et.al.|[2603.27012](http://arxiv.org/abs/2603.27012)|null|
|**2026-03-31**|**DFM-VLA: Iterative Action Refinement for Robot Manipulation via Discrete Flow Matching**|Jiayi Chen et.al.|[2603.26320](http://arxiv.org/abs/2603.26320)|null|
|**2026-03-26**|**Towards Embodied AI with MuscleMimic: Unlocking full-body musculoskeletal motor learning at scale**|Chengkun Li et.al.|[2603.25544](http://arxiv.org/abs/2603.25544)|null|
|**2026-03-26**|**$π$ , But Make It Fly: Physics-Guided Transfer of VLA Models to Aerial Manipulation**|Johnathan Tucker et.al.|[2603.25038](http://arxiv.org/abs/2603.25038)|null|
|**2026-03-25**|**FODMP: Fast One-Step Diffusion of Movement Primitives Generation for Time-Dependent Robot Actions**|Xirui Shi et.al.|[2603.24806](http://arxiv.org/abs/2603.24806)|null|
|**2026-03-24**|**Efficient Hybrid SE(3)-Equivariant Visuomotor Flow Policy via Spherical Harmonics for Robot Manipulation**|Qinglun Zhang et.al.|[2603.23227](http://arxiv.org/abs/2603.23227)|null|
|**2026-03-24**|**DecompGrind: A Decomposition Framework for Robotic Grinding via Cutting-Surface Planning and Contact-Force Adaptation**|Shunsuke Araki et.al.|[2603.22859](http://arxiv.org/abs/2603.22859)|null|
|**2026-03-24**|**SG-VLA: Learning Spatially-Grounded Vision-Language-Action Models for Mobile Manipulation**|Ruisen Tu et.al.|[2603.22760](http://arxiv.org/abs/2603.22760)|null|
|**2026-03-19**|**From Inference Efficiency to Embodied Efficiency: Revisiting Efficiency Metrics for Vision-Language-Action Models**|Zhuofan Li et.al.|[2603.19131](http://arxiv.org/abs/2603.19131)|null|
|**2026-03-19**|**V-Dreamer: Automating Robotic Simulation and Trajectory Synthesis via Video Generation Priors**|Songjia He et.al.|[2603.18811](http://arxiv.org/abs/2603.18811)|null|
|**2026-03-18**|**Generative Control as Optimization: Time Unconditional Flow Matching for Adaptive and Robust Robotic Control**|Zunzhe Zhang et.al.|[2603.17834](http://arxiv.org/abs/2603.17834)|null|
|**2026-03-18**|**VolumeDP: Modeling Volumetric Representation for Manipulation Policy Learning**|Tianxing Zhou et.al.|[2603.17720](http://arxiv.org/abs/2603.17720)|null|
|**2026-03-17**|**MolmoB0T: Large-Scale Simulation Enables Zero-Shot Manipulation**|Abhay Deshpande et.al.|[2603.16861](http://arxiv.org/abs/2603.16861)|null|
|**2026-03-17**|**Conservative Offline Robot Policy Learning via Posterior-Transition Reweighting**|Wanpeng Zhang et.al.|[2603.16542](http://arxiv.org/abs/2603.16542)|null|
|**2026-03-17**|**Towards the Vision-Sound-Language-Action Paradigm: The HEAR Framework for Sound-Centric Manipulation**|Chang Nie et.al.|[2603.16086](http://arxiv.org/abs/2603.16086)|null|
|**2026-03-22**|**Large Reward Models: Generalizable Online Robot Reward Generation with Vision-Language Models**|Yanru Wu et.al.|[2603.16065](http://arxiv.org/abs/2603.16065)|null|
|**2026-03-16**|**CorrectionPlanner: Self-Correction Planner with Reinforcement Learning in Autonomous Driving**|Yihong Guo et.al.|[2603.15771](http://arxiv.org/abs/2603.15771)|null|
|**2026-03-16**|**You've Got a Golden Ticket: Improving Generative Robot Policies With A Single Noise Vector**|Omkar Patil et.al.|[2603.15757](http://arxiv.org/abs/2603.15757)|null|
|**2026-03-16**|**From Passive Observer to Active Critic: Reinforcement Learning Elicits Process Reasoning for Robotic Manipulation**|Yibin Liu et.al.|[2603.15600](http://arxiv.org/abs/2603.15600)|null|
|**2026-03-16**|**MoE-ACT: Scaling Multi-Task Bimanual Manipulation with Sparse Language-Conditioned Mixture-of-Experts Transformers**|Kangjun Guo et.al.|[2603.15265](http://arxiv.org/abs/2603.15265)|null|
|**2026-03-16**|**HapticVLA: Contact-Rich Manipulation via Vision-Language-Action Model without Inference-Time Tactile Sensing**|Konstantin Gubernatorov et.al.|[2603.15257](http://arxiv.org/abs/2603.15257)|null|
|**2026-03-16**|**KiRAS: Keyframe Guided Self-Imitation for Robust and Adaptive Skill Learning in Quadruped Robots**|Xiaoyi Wei et.al.|[2603.15179](http://arxiv.org/abs/2603.15179)|null|

[contributors-shield]: https://img.shields.io/github/contributors/HuJiaming11/rl-arxiv-daily.svg?style=for-the-badge
[contributors-url]: https://github.com/HuJiaming11/rl-arxiv-daily/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/HuJiaming11/rl-arxiv-daily.svg?style=for-the-badge
[forks-url]: https://github.com/HuJiaming11/rl-arxiv-daily/network/members
[stars-shield]: https://img.shields.io/github/stars/HuJiaming11/rl-arxiv-daily.svg?style=for-the-badge
[stars-url]: https://github.com/HuJiaming11/rl-arxiv-daily/stargazers
[issues-shield]: https://img.shields.io/github/issues/HuJiaming11/rl-arxiv-daily.svg?style=for-the-badge
[issues-url]: https://github.com/HuJiaming11/rl-arxiv-daily/issues

