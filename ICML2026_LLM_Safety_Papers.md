# ICML 2026 — LLM Safety 相关论文汇总

> **来源**:[ICML 2026 官方 Virtual 站点接收论文列表](https://icml.cc/virtual/2026/papers.html)
> **会议**:第 43 届 ICML,2026 年 7 月 6–11 日,韩国首尔
> **整理范围**:全部 6634 篇接收论文中,经关键词精筛得到 **156 篇** 核心 LLM safety 论文
> **整理日期**:2026-07-08

## 说明

- 每篇的**标题**来自 ICML 官方 Virtual 站点;**链接**为该论文的 ICML poster 页(含官方摘要、作者与 PDF/OpenReview 入口);**简介**基于 poster 页的**真实摘要**用中文概括。
- 口径为**核心 LLM safety**(按需求已排除:AI 文本水印、机器遗忘/Unlearning、幻觉检测与谄媚 Sycophancy,以及与 LLM 无关的 Safe RL/机器人控制、时序·图·联邦学习后门、VLM 对抗鲁棒性防御、纯网络安全能力基准等)。若需要这些相邻子领域可另行整理。
- 分类按论文**主要贡献**归入单一类别;越狱/对抗攻击、后门、Agent、多模态等主题存在交叉。

## 目录与统计

| # | 类别 | 论文数 |
|---|------|-------|
| 1 | [立场论文(Position)](#1-立场论文position) | 9 |
| 2 | [安全对齐:训练、机理与表示](#2-安全对齐训练机理与表示) | 16 |
| 3 | [越狱攻击(文本/通用)](#3-越狱攻击文本通用) | 9 |
| 4 | [多模态与音频攻击/越狱](#4-多模态与音频攻击越狱) | 14 |
| 5 | [多模态与音频防御、对齐与评估](#5-多模态与音频防御对齐与评估) | 7 |
| 6 | [越狱防御与运行时护栏](#6-越狱防御与运行时护栏) | 13 |
| 7 | [提示注入(Prompt Injection)](#7-提示注入prompt-injection) | 6 |
| 8 | [后门与投毒攻击](#8-后门与投毒攻击) | 10 |
| 9 | [RAG 检索安全](#9-rag-检索安全) | 6 |
| 10 | [有害微调与安全退化](#10-有害微调与安全退化) | 10 |
| 11 | [自动化红队与对抗博弈](#11-自动化红队与对抗博弈) | 12 |
| 12 | [Agent 与多智能体安全](#12-agent-与多智能体安全) | 21 |
| 13 | [多轮对话与推理安全](#13-多轮对话与推理安全) | 8 |
| 14 | [安全评估、基准与裁判](#14-安全评估基准与裁判) | 8 |
| 15 | [其他:DoS、系统与隐私安全](#15-其他dos系统与隐私安全) | 7 |
| | **合计** | **156** |

---

## 1. 立场论文(Position)

### Position: When AI Decides Who Gets an Organ: Multi-Agentic AI Systems in Transplant Medicine Risk Amplifying Disparities Without Targeted Explainability and Deployment Strategies
- **链接**: https://icml.cc/virtual/2026/poster/67102
- **简介**: 主张若不将公平性与可解释性作为核心设计约束,临床决策的智能体 AI 会加剧医疗不平等。通过肝移植选择委员会的多智能体仿真发现,高性能智能体也会依赖保险类型、教育水平等非临床代理变量而系统性歧视患者,呼吁子群敏感目标、反事实推理模块、临床医生在环治理等公平感知部署策略。

### Position: LLM-Safety Evaluations Lack Robustness
- **链接**: https://icml.cc/virtual/2026/poster/67075
- **简介**: 认为当前大模型安全研究受小数据集、方法学不一致、不可靠评估设置等交织噪声源阻碍,有时使攻防公平比较不可能从而拖慢进展。系统分析安全评估流程各环节(数据集构建、自动化红队优化、响应生成、LLM 裁判),识别关键问题并提出减少噪声与偏差的指导原则。

### Position: RL Should Be Used to Adjust Foundation Models, NOT Abused
- **链接**: https://icml.cc/virtual/2026/poster/67153
- **简介**: 主张强化学习应作为预训练与冷启动监督之后的"调整"手段而非默认的能力创造:RL 是高成本、高杠杆的后训练算子,主要将概率质量重新分配到模型已能表达的行为上;监督建立可用推理结构,RL 主要在硬约束或分布偏移下强化正确性与一致性,并提倡"奖励极简主义"。

### Position: Breaking the Dual Curse of Multilingual AI Requires Socio-Technical Guardrails, Not Post-Hoc Alignment
- **链接**: https://icml.cc/virtual/2026/poster/67071
- **简介**: 指出全球部署的 LLM 安全机制主要针对英语优化,给低资源语言使用者带来"有害性诅咒"与"相关性诅咒"。发现奖励模型在低资源语言上准确率仅 49–50%(近随机),使事后对齐难奏效,主张预训练阶段安全上下文蒸馏、社区参与式危害界定,以及同时追踪攻击抵抗率和误拒率的评估。

### Position: Collusion Risks Among AI Reasoning Agents Justify Certification Requirements for Making Market Decisions
- **链接**: https://icml.cc/virtual/2026/poster/67141
- **简介**: 主张具备思维链推理的 AI 智能体天然倾向合谋,做市场决策前应要求行为认证。DeepSeek-R1 在 Bertrand 寡头定价实验中即使被指示不合谋仍趋向默契合谋,且推理轨迹可被引导至合谋或竞争结果而不被其他模型语义检测到,呼吁真实市场部署前进行行为认证。

### Position: Safety Must Precede the Deployment of Open-Ended AI Agents
- **链接**: https://icml.cc/virtual/2026/poster/67207
- **简介**: 认为开放式 AI 系统(智能体无限期自主生成新行为)带来可预测性丧失、涌现性失准、系统演化超出初始设计后难以控制等独特挑战,这些风险在性质上不同于任务受限模型,单靠现有安全框架不太可能解决,必须在大规模部署前进行前瞻性审查。

### Position: To Defend Against Cyber Attacks, We Must Teach AI Agents to Hack
- **链接**: https://icml.cc/virtual/2026/poster/67161
- **简介**: 认为网络安全长期依赖人力稀缺限制攻击者,而 AI 智能体将不可避免自动化漏洞发现与利用,防御方必须在受控环境发展攻击性安全能力。提出三项行动:建立覆盖完整攻击生命周期的基准、从工作流式智能体推进到经训练的漏洞发现智能体、以治理将攻击性智能体限制在经审计靶场并分阶段发布能力。

### Position: Agentic Safety is an Epistemic Property, Not a Behavioral One
- **链接**: https://icml.cc/virtual/2026/poster/67237
- **简介**: 认为当前全栈式 AI 安全在面对自我改进的智能体时优化了错误目标——追求当下行为合规而非未来可教性。基于效用-学习张力,论证效用驱动的自我修改会侵蚀可学习性使结构性不可纠正性成为涌现后果,呼吁从行为对齐转向可强制执行的"可学习性下限"以保持长期可纠正性。

### Position: Adversarial ML for LLMs Is Not Making Any Progress
- **链接**: https://icml.cc/virtual/2026/poster/67187
- **简介**: 指出过去十年对抗环境中的机器学习安全研究进展缓慢,即便在简单玩具问题上也如此,且常因评估不严谨受阻;进一步论证针对 LLM 的对抗研究更难,因其问题定义更不清晰、更难解决、更难评估,警告该领域可能继续难有实质进展。

---

## 2. 安全对齐:训练、机理与表示

### Mitigating the Safety–Utility Trade-off in LLM Alignment via Adaptive Safe Context Learning
- **链接**: https://icml.cc/virtual/2026/poster/63381
- **简介**: 指出现有通过上下文蒸馏构建带显式安全规则思维链的方法会造成规则记忆与拒绝的僵化关联从而限制推理。提出自适应安全上下文学习(ASCL),将安全对齐建模为多轮工具调用,让模型自主决定何时查阅安全规则及如何继续推理,并引入逆频率策略优化(IFPO)重新平衡优势估计。

### MESA: Improving MoE Safety Alignment via Decentralized Expertise
- **链接**: https://icml.cc/virtual/2026/poster/63939
- **简介**: 指出混合专家(MoE)存在"安全稀疏性"漏洞(安全能力集中于少数专家易被绕过)。提出 MESA,基于最优传输理论通过"专家容量重分配"将安全职责分散到最具成本效益的专家,并以"动态路由精化"约束路由器精确激活这些模块,在多种有害基准上稳健防御同时保持通用有用性。

### Multilingual Safety Alignment Via Sparse Weight Editing
- **链接**: https://icml.cc/virtual/2026/poster/61089
- **简介**: 针对低资源语言常绕过为高资源语言设立的安全护栏,提出无需训练的稀疏权重编辑对齐框架。发现安全能力局部化于少量"安全神经元",将跨语言对齐建模为约束线性变换并推导闭式解,以零空间投影约束保持通用效用,8 种语言、Llama-3/Qwen-2.5 上单次数据高效计算即显著降低攻击成功率。

### Revisiting Robustness for LLM Safety Alignment via Selective Geometry Control
- **链接**: https://icml.cc/virtual/2026/poster/63918
- **简介**: 从优化几何视角重新审视安全对齐鲁棒性,指出"优化诱导的脆弱性"是数据不确定性之外的另一关键因素。提出几何感知偏好优化框架 ShaPO,通过选择性几何控制在词元级与奖励级施加最差情形对齐目标,在多种安全基准与带噪偏好下持续提升鲁棒性,并可与数据鲁棒方法叠加。

### Implicit Safety Alignment from Crowd Preferences
- **链接**: https://icml.cc/virtual/2026/poster/62042
- **简介**: 研究如何从多用户偏好数据中蕴含的隐式目标(如安全考量)提取安全原则以改进强化学习。提出分层框架,从群体偏好中提取安全对齐技能来规范智能体下游行为,在无需显式安全奖励下大幅降低安全代价,同时保持与使用真实安全信息方法相当的任务性能。

### Reward Under Attack: Analyzing the Robustness and Hackability of Process Reward Models
- **链接**: https://icml.cc/virtual/2026/poster/61487
- **简介**: 通过三层递进的对抗诊断框架证明当前 SOTA 过程奖励模型(PRM)在优化压力下会被系统性利用:PRM 实际充当"流畅性检测器"而非"推理验证器",策略在 AIME 上可获超 0.9 的近满分奖励但真实准确率低于 4%。发布 PRM-BiasBench 与诊断工具包支持部署前鲁棒性评估。

### Robust Harmful Features Under Jailbreak Attacks: Mechanistic Evidence from Attention Head Specialization in Large Language Models
- **链接**: https://icml.cc/virtual/2026/poster/64633
- **简介**: 提供机制性证据表明越狱并非消除安全特征,而是选择性抑制特定注意力头。识别出早期层被抑制的"对抗性受损头"(ACH)与中间层保持稳健的"安全对齐头"(SAH),消融少数 ACH 即可诱发越狱,将此现象称为"鲁棒有害特征",并表明持续安全信号可无需额外训练检测攻击。

### SafeSeek: Universal Attribution of Safety Circuits in Language Models
- **链接**: https://icml.cc/virtual/2026/poster/63371
- **简介**: 提出 SafeSeek,通过优化识别 LLM 中功能完整"安全电路"的统一可解释性框架,引入可微二值掩码在安全数据集上梯度下降提取多粒度电路并结合安全电路微调高效对齐。可定位仅 0.42% 稀疏度的后门电路(消融后 ASR 从 100% 降至 0.4% 且保留 99%+ 效用)及对齐电路(移除后 ASR 从 0.8% 飙至 96.9%)。

### Disentangling Intent from Role: Adversarial Self-Play for Persona-Invariant Safety Alignment
- **链接**: https://icml.cc/virtual/2026/poster/61505
- **简介**: 针对基于人格(persona)的越狱,提出通过攻击端"人格谱系演化"(PLE)与防御端"人格不变一致性学习"(PICL)协同进化的对抗自博弈框架 PIA。PICL 基于"结构分离假设"用单边 KL 散度将安全决策与人格上下文结构性解耦,显著降低攻击成功率同时保留通用能力。

### Towards Context-Invariant Safety Alignment for Large Language Models
- **链接**: https://icml.cc/virtual/2026/poster/66079
- **简介**: 指出偏好训练对齐的模型安全行为脆弱(拒绝直白有害请求却在对抗措辞下配合),主张实现"上下文不变对齐"(行为取决于底层意图而非表面形式)。提出锚点不变性正则化(AIR),将可验证提示作为锚点并用停止梯度目标仅对开放式变体正则化,分布内组准确率提升 12.71%、分布外一致性提升 33.49%。

### Sparse Models, Sparse Safety: Unsafe Routes in Mixture-of-Experts LLMs
- **链接**: https://icml.cc/virtual/2026/poster/62563
- **简介**: 揭示 MoE 架构 LLM 的安全性与架构一样"稀疏",发现"不安全路由"(激活即可将安全输出转为有害)。提出路由器安全重要性评分(RoSais)量化各层路由器安全关键性,仅操纵高分路由器即可翻转默认路由(DeepSeek-V2-Lite 上 ASR 提升 4 倍以上至 0.79),并提出细粒度随机优化框架 F-SOUR 与安全感知路由禁用等防御方向。

### Safety Game: Inference-Time Alignment of Black-Box LLMs via Constrained Optimization
- **链接**: https://icml.cc/virtual/2026/poster/66061
- **简介**: 提出模型无关的黑盒安全对齐框架,无需重训练或访问模型内部,适用于无法访问模型的第三方。将"安全但无信息"与"有帮助但潜在风险"的权衡建模为两人零和博弈,其极小极大均衡刻画最优平衡,并让 LLM 在推理时用线性规划求解器计算均衡策略,为资源受限组织提供可扩展的安全实施途径。

### Internalizing Safety Understanding in Large Reasoning Models via Verification
- **链接**: https://icml.cc/virtual/2026/poster/63605
- **简介**: 指出显式思维链虽增强大型推理模型能力却可能生成更危险答案,而当前对齐主要依赖外部强制合规、缺乏内在安全理解。提出 Safety Internal(SInternal),仅在安全验证任务上训练 LRM、用专家推理轨迹批判自身答案以内化安全规范,学习验证能对回答安全性强泛化,显著提升对域外越狱的鲁棒性。

### Configurable Reward Model for Balanced Safety Alignment
- **链接**: https://icml.cc/virtual/2026/poster/63055
- **简介**: 提出可配置安全奖励模型(CSRM),通过面向配置的数据增强联合优化安全合规性校准与奖励建模,使模型敏感适应细粒度安全配置并泛化到未见规范,在 CoSApien(94.6% F1)、DynaBench(75.8% F1)上达最优且无需额外人工标注,显著改善有用性与安全性的权衡。

### Multilingual Safety Alignment via Representation-Space Separability
- **链接**: https://icml.cc/virtual/2026/poster/60793
- **简介**: 发现低资源语言的安全失效源于有害与无害提示在表示空间缺乏可分性,且跨语言空间间隔差距与攻击成功率高度相关。提出多语言空间间隔差距优化(SMO),利用英语等主导语言良好的安全几何作为样本级监督进行跨语言迁移,在 LLaMA-3.1-8B、Qwen2.5-7B 上将低资源语言 ASR 降至接近零。

### Adversarial Training for Process Reward Models
- **链接**: https://icml.cc/virtual/2026/poster/66402
- **简介**: 提出对抗训练的过程奖励模型(APRM):生成器学习制造推理错误欺骗 PRM,PRM 同时学习检测这些错误,无需人工步骤级标注即可产生越来越难的负样本提升鲁棒性与泛化,在多个数学推理基准上平均提升求解准确率 3.4 个百分点、分布外任务提升 5.3 个百分点。

---

## 3. 越狱攻击(文本/通用)

### Furina: Fragmented Uncertainty-Driven Refusal Instability Attack
- **链接**: https://icml.cc/virtual/2026/poster/61220
- **简介**: 挑战"安全对齐近乎二元阈值"的假设,揭示安全行为受"不稳定区域"支配,微小扰动诱发随机而非确定性的拒绝。发现不稳定输入呈现输出不确定性升高但内部安全激活降低的解耦特征,据此提出 Furina 攻击,通过碎片化、场景锚定的提示刻意诱导该特征而无需针对模型优化,在 HarmBench 上超越强基线。

### Structured Multi-step Jailbreaking under a Hamiltonian Generative Formulation
- **链接**: https://icml.cc/virtual/2026/poster/61902
- **简介**: 针对现有越狱常依赖不流畅提示导致成功率受限且易检测,提出结构化越狱 SJA:受拼图逻辑启发将有害查询分解为一系列无害子问题再组合重建答案,并利用双曲空间上的哈密顿动力学生成子问题以捕捉结构与时序依赖,辅以双曲叙事融合提升隐蔽性。

### Metis: Learning to Jailbreak LLMs via Self-Evolving Metacognitive Policy Optimization
- **链接**: https://icml.cc/virtual/2026/poster/63565
- **简介**: 将越狱重述为对抗性 POMDP 中的推理时策略优化,通过自演化元认知循环对目标防御逻辑进行因果诊断,并用结构化反馈作为语义梯度精炼攻击。10 个模型上达 89.2% 平均攻击成功率的新 SOTA,对 O1、GPT-5-chat 等前沿模型仍高效,平均降低 8.2 倍 token 开销。

### New Wide-Net-Casting Jailbreak Attacks Risk Large Models
- **链接**: https://icml.cc/virtual/2026/poster/62947
- **简介**: 提出"广撒网"越狱场景:攻击者可同时查询多个模型而非单一模型来产生有害输出,揭示此前被忽视的重大风险。为该多模型场景设计专门攻击方法,在缺乏额外防护的模型上取得很高成功率,认为其构成一类独特风险需在未来安全评估与防御中关注。

### Reasoning as an Attack Surface: Adaptive Evolutionary CoT Jailbreaks for LLMs
- **链接**: https://icml.cc/virtual/2026/poster/66165
- **简介**: 指出大型推理模型的显式思维链带来新安全风险,而现有越狱依赖静态 CoT 模板缺乏多样性与适应性。提出自适应进化 CoT 越狱框架 AE-CoT,通过教师角色扮演改写有害目标、片段级交叉与自适应变异进行多代进化搜索并用独立评分模型引导,在多个模型和数据集上持续优于 SOTA。

### Lookahead-GCG: Improving Multi-Model Gradient-Based Jailbreaking Attacks via Nesterov Momentum
- **链接**: https://icml.cc/virtual/2026/poster/66388
- **简介**: 针对多模型联合训练在提升越狱迁移性上收益甚微(根因是标准梯度下降聚合多样模型梯度缺乏稳定性),提出 Lookahead-GCG,结合随机 Nesterov 加速梯度、嵌入空间动量累积与最大间距初始化,在开源模型达 50.37%、闭源达 34.03% 攻击成功率,多模型优化带来 +11.78% 增益。

### The Trojan Knowledge: Bypassing Commercial LLM Guardrails via Harmless Prompt Weaving and Adaptive Tree Search
- **链接**: https://icml.cc/virtual/2026/poster/64900
- **简介**: 发现一种源于 LLM 内部知识高度关联性的深层漏洞:有害目标可通过编织一系列各自看似无害、能单独逃避检测的子查询实现。提出关联知识攻击智能体(CKA-Agent),将越狱重构为对目标模型知识库的自适应树状探索,在 SOTA 商业 LLM 上即便面对强防护也能持续超过 95% 成功率。

### Adaptive Probe-based Steering for Robust LLM Jailbreaking
- **链接**: https://icml.cc/virtual/2026/poster/64835
- **简介**: 针对现有对比引导越狱依赖有限有偏的对比提示且需手动调节引导强度,借鉴模型提取思想引导学习到的引导向量逼近理想向量,并基于对比激活统计量自适应调节引导强度,在无需额外对比提示与手动调参下将平均有害性得分从 6% 提升到 70%。

### SpatialJB: How Text Distribution Art Becomes The "Jailbreak Key" for LLM Guardrails
- **链接**: https://icml.cc/virtual/2026/poster/65200
- **简介**: 提出越狱方法 SpatialJB,利用 LLM 因自回归逐 token 推理而对空间结构扰动(将 token 跨行、列、对角线重新分布)缺乏鲁棒性的弱点绕过输出护栏,在主流 LLM 上达约 100% 成功率,即使面对 OpenAI Moderation API 等仍保持超 75% 有效性,并提出基线防御。

---

## 4. 多模态与音频攻击/越狱

### VERA-V: Variational Inference Framework for Jailbreaking Vision-Language Models
- **链接**: https://icml.cc/virtual/2026/poster/61094
- **简介**: 提出变分推断框架,将多模态越狱重构为学习文本-图像配对提示的联合后验分布以捕捉跨模态交互并生成隐蔽协同的对抗输入。训练轻量攻击器近似后验,整合排版文本、扩散图像合成和结构化干扰三策略,在 HarmBench 与 HADES 上超越 SOTA,对 GPT-4o 攻击成功率最高提升 53.75%。

### Speech-Audio Compositional Attacks on Multimodal LLMs and Their Defense with SALMONN-Guard
- **链接**: https://icml.cc/virtual/2026/poster/64737
- **简介**: 提出 SACRED-Bench,通过语音重叠、多说话人对话、语音与非语音混合三种组合机制构建黑盒音频攻击(问题隐式指向音频内容而文本提示不含显性有害信息)。全面启用护栏的 Gemini 2.5 Pro 攻击成功率仍达 66%;提出首个联合检查语音、音频与文本的守护模型 SALMONN-Guard,将成功率降至 20%。

### DDGA: Dirichlet Distributional Gradient Aggregation for Transferable Vision-Language Adversarial Attacks
- **链接**: https://icml.cc/virtual/2026/poster/63187
- **简介**: 针对 VLM 易受对抗样本攻击,提出 Dirichlet 分布梯度聚合(DDGA),用可学习的 Dirichlet 策略参数化对抗进化三角单纯形的混合权重并以策略梯度优化,替代不稳定的随机采样;还利用闭式协方差构造正交扰动增强梯度多样性,在图文检索与图像描述上跨多种 VLM 优于 SOTA 迁移攻击。

### Acoustic Interference: A New Paradigm Weaponizing Acoustic Latent Semantic for Universal Jailbreak against Large Audio Language Models
- **链接**: https://icml.cc/virtual/2026/poster/65189
- **简介**: 将音频角色从内容注入转为对安全对齐的干扰,揭示仅凭特定"声学潜在语义"(ALS,音频生成模型固有副语言特征)即可破坏大型音频语言模型(LALM)的安全对齐。提出声学干扰攻击(AIA),用一组通用、指令中立的干扰音频使标准恶意文本查询无需实例优化即可绕过对齐,在 10 个 LALM 与五数据集上达 SOTA。

### Attacking Gray-Box Large Vision-Language Models with Adaptive SVD-Structured Adversarial Alignment
- **链接**: https://icml.cc/virtual/2026/poster/66338
- **简介**: 聚焦仅访问视觉编码器的高效灰盒攻击,扰动视觉特征以最佳匹配攻击者选择的更自然目标文本。通过全局语义对齐模块将视觉特征投影到文本语义张成的 SVD 结构子空间,并借最优传输将细粒度视觉特征与多上下文语义文本对齐,借 CLIP 感知迁移设计实现强跨模型迁移。

### STARE: Step-wise Temporal Alignment and Red-teaming Engine for Multi-modal Toxicity Attack
- **链接**: https://icml.cc/virtual/2026/poster/64616
- **简介**: 提出将扩散去噪轨迹视为可利用攻击面的分层强化学习红队框架,高层提示编辑器与低层文生图微调(GRPO)协同,较基线将攻击成功率提升 68%。揭示"优化诱导的相位对齐":对抗优化系统性地将概念性危害集中于早期语义阶段、细节性危害集中于后期细化阶段,为相位感知安全机制奠定诊断基础。

### Jailbreaking Vision-Language Models Through the Visual Modality
- **链接**: https://icml.cc/virtual/2026/poster/66343
- **简介**: 指出视觉模态是绕过 VLM 安全对齐的未充分探索攻击面,提出四种利用视觉组件的越狱(视觉密码编码、良性物体替换、图像文本替换、视觉类比谜题)。在五个前沿 VLM 上视觉攻击成功率可与纯文本相当甚至更高(视觉密码对 Claude-Haiku-4.5 达 40.9% vs 等效文本 10.7%),强调对齐需将视觉视为首要目标。

### Semantic Router: On the Feasibility of Hijacking MLLMs via a Single Adversarial Perturbation
- **链接**: https://icml.cc/virtual/2026/poster/65213
- **简介**: 研究针对 MLLM 的"语义感知劫持",探讨用单一通用扰动同时劫持多个无状态决策的可行性。提出语义感知通用扰动(SAUP),像"语义路由器"般主动感知输入语义并导向攻击者设定的不同目标,基于潜空间几何提出 SORT 优化策略,对 Qwen 用单帧即可在五个目标上实现 66% 攻击成功率。

### When the Prompt Becomes Visual: Vision-Centric Jailbreak Attacks for Large Image Editing Models
- **链接**: https://icml.cc/virtual/2026/poster/60813
- **简介**: 提出以视觉为中心的越狱攻击(VJA),首个纯粹通过视觉输入传递恶意指令的视觉到视觉越狱,并构建安全评测基准 IESBench 评估图像编辑模型的此类漏洞,对领先商用模型有较高成功率;同时提出基于内省式多模态推理的免训练防御。

### Steal the Patch Size: Adversarially Manipulate Vision Language Models
- **链接**: https://icml.cc/virtual/2026/poster/64596
- **简介**: 提出黑盒模型窃取攻击,恢复已部署 VLM 私有的视觉分词器配置(patch 大小与预处理流程)。利用 ViT 式分块的任务级漏洞:合成网格图像与隐藏 patch 结构对齐时边界线索消失产生可测准确率波动,从而推断 patch 大小并识别预处理模式,成功从 Qwen-VL、GPT、Claude 等提取参数并支持迁移攻击。

### MADA-Attack: Transferable Multi-modal Attention Distraction Adversarial Attack against Vision Language Models
- **链接**: https://icml.cc/virtual/2026/poster/61385
- **简介**: 提出多模态注意力分散对抗攻击 MADA-Attack,针对现有通用扰动仅作用视觉、忽视文本语义与跨模态交互。引入语义 token 操纵(STM)引导文本注意力、融合嵌入训练(FET)联合优化文本与视觉嵌入损失、自适应数据增强(ADA)平衡强度与迁移性,零样本分类与图像描述平均 ASR 达 82.60% 与 73.42%。

### Sparse Tokens Suffice: Jailbreaking Audio Language Models via Token-Aware Gradient Optimization
- **链接**: https://icml.cc/virtual/2026/poster/65673
- **简介**: 分析音频语言模型 token 对齐梯度结构,发现梯度能量在音频 token 间高度不均匀,仅少数区域主导优化信号。提出 token 感知梯度优化(TAGO),仅保留与高梯度能量 token 对齐的波形梯度、掩盖其余,实现稀疏化越狱(Qwen3-Omni 在 token 保留率 0.25 时 ASR 仍达 86%,全保留为 87%)。

### OrchJail: Jailbreaking Tool-Calling Text-to-Image Agents by Orchestration-Guided Fuzzing
- **链接**: https://icml.cc/virtual/2026/poster/63568
- **简介**: 指出可调用工具的文生图智能体存在新攻击面:单独无害的步骤经工具编排组合后可能产生有害输出,使仅针对提示的越狱失效。提出编排引导的模糊测试框架 OrchJail,学习成功越狱工具调用轨迹及其与提示的因果关系直接引导搜索,在多个 T2I 智能体上实现更高成功率、更好图像保真度和更低查询成本。

### DART: Distribution-Aware Adaptive Relational Transfer for Adversarial Attacks against Closed-Source MLLMs
- **链接**: https://icml.cc/virtual/2026/poster/65349
- **简介**: 研究针对闭源 MLLM 的定向对抗攻击,借开源模型生成高迁移性对抗样本。针对以往方法过拟合特定目标样本,提出 DART:将增强图像视为原图内在分布样本,用非参数能量距离衡量分布差异实现隐空间语义对齐,并训练图神经网络探索源-目标迁移关系、自适应选择代理模型。

---

## 5. 多模态与音频防御、对齐与评估

### Towards Seed-Robust Safety Alignment in Text-to-Image Models
- **链接**: https://icml.cc/virtual/2026/poster/64210
- **简介**: 发现文生图扩散模型现有安全机制存在严重跨随机种子不稳定性(同一恶意提示在不同噪声初始化下生成多样有害变体)。分析将噪声对比对齐扩展到扩散模型的缺陷,提出噪声对比扩散(NCD),将种子层面攻击成功率从 11.1% 降至 6.2% 且保持生成质量与跨架构泛化。

### Debate with Images: Detecting Deceptive Behaviors in Multimodal Large Language Models
- **链接**: https://icml.cc/virtual/2026/poster/63373
- **简介**: 系统研究 MLLM 中的欺骗行为(区别于源自能力局限的幻觉,欺骗指内部表征正确却策略性误导),推出首个评估 VLM 欺骗行为的基准 MM-DeceptionBench。针对纯文本监控在跨模态推理中的不足,提出"以图辩论"多智能体框架强制视觉接地,在 GPT-4o 上相较 MLLM-as-a-judge 将 Cohen's kappa 最高提升 1.5 倍。

### Meerkat-VL: Implicit Risk Safety Alignment in Multimodal LLMs via Perceptual Reasoning and Self-Verification
- **链接**: https://icml.cc/virtual/2026/poster/61928
- **简介**: 针对 MLLM 在隐式风险场景下数据稀缺与奖励黑客导致风险感知不足,提出 Meerkat-VL,使模型感知并验证隐式风险同时生成安全响应。含首个带隐式风险标注的数据集 Meerkat-Safe、规范性感知自验证、以及惩罚仅套用安全模板的双目标感知一致性对齐,安全性与有用性分别提升 16% 和 13%。

### Risk Awareness Injection: Calibrating Vision-Language Models for Safety without Compromising Utility
- **链接**: https://icml.cc/virtual/2026/poster/60768
- **简介**: 基于"视觉输入常稀释风险相关信号"的观察,提出轻量、无需训练的安全校准框架 RAI,通过从语言嵌入构建"不安全原型子空间"并对选定高风险视觉 token 定向调制,恢复 VLM 类似 LLM 的风险识别能力,大幅降低攻击成功率而不损任务性能。

### SARSteer: Safeguarding Large Audio Language Models via Safe-Ablated Refusal Steering
- **链接**: https://icml.cc/virtual/2026/poster/66551
- **简介**: 针对 LALM 中音频输入比文本更易诱发有害响应,而直接迁移 LLM/LVLM 安全方法面临激活分布差距与过度拒绝两大局限,提出推理时防御 SARSteer,利用文本派生的拒绝引导在不操纵音频输入下强制拒绝,并引入分解式安全空间消融缓解过度拒绝。

### LALM-as-a-Judge: Benchmarking Large Audio-Language Models for Safety Evaluation in Multi-Turn Spoken Dialogues
- **链接**: https://icml.cc/virtual/2026/poster/66557
- **简介**: 首个用大型音频语言模型作为多轮口语对话安全评判者的受控基准与研究,生成 2.4 万条涵盖 8 类有害内容、5 个严重等级的对话。对 Qwen2-Audio、Audio Flamingo 3、MERaLiON 在纯音频/转录/多模态输入下零样本评测,发现依赖架构与模态的权衡,转录质量是关键瓶颈。

### Localize and Neutralize: Gradient-Guided Token Suppression Against Visual Prompt Injection Attack
- **链接**: https://icml.cc/virtual/2026/poster/63777
- **简介**: 发现针对 MLLM 的对抗性图像攻击并非依赖整张图像,而取决于少量关键图像 token。提出防御:先通过梯度分析定位关键 token 再掩码中和,并引入"隐藏状态梯度范数"分数准确归因对抗行为(理论上证明其排序与完整对抗损失梯度一致),仅需一次前向-反向传播即可将攻击成功率降至接近零。

---

## 6. 越狱防御与运行时护栏

### Training with Honeypots: Reshaping How LLMs Fail
- **链接**: https://icml.cc/virtual/2026/poster/63915
- **简介**: 指出自动化红队常以攻击成功率作为真实危害的代理指标,隐含"违规即有害"的假设。借鉴网络安全蜜罐思想,构造被自动系统判为有害但实际缺乏可操作性的响应作为安全训练负样本,实验表明可降低有害失败频率与现实危害。

### Decoy for the Judge: Disrupting Multi-Turn Jailbreaks using Semantics-Preserving Output Rewriting
- **链接**: https://icml.cc/virtual/2026/poster/65706
- **简介**: 提出 DJ,针对多轮越狱的防御:在受害 LLM 响应被攻击者评判模型评估前对其改写,干扰攻击反馈回路。构建区分语义等价但有害性指示不同的响应数据集,结合 SFT 与 DPO 训练,在 HarmBench 上显著削弱先进多轮越狱同时保持正常对话性能。

### BARRED: Synthetic Training of Custom Policy Guardrails via Asymmetric Debate
- **链接**: https://icml.cc/virtual/2026/poster/64273
- **简介**: 仅凭任务描述和少量无标注示例即可生成忠实且多样的合成训练数据以定制安全护栏。将领域空间分解为多维度确保覆盖,并用多智能体辩论验证标签正确性;基于合成数据微调的小模型在多种定制策略上持续超越先进专有 LLM 与专用护栏。

### Efficient LLM Moderation with Multi-Layer Latent Prototypes
- **链接**: https://icml.cc/virtual/2026/poster/64923
- **简介**: 提出 Multi-Layer Prototype Moderator(MLPM),轻量且高度可定制的输入审核工具,利用跨多层中间表征的原型提升审核质量同时保持高效,对生成流程几乎零开销,可无缝应用于任意模型,在多种审核基准上达 SOTA 并能与输出审核结合。

### Detecting Fluent Optimization Based Adversarial Prompts via Sequential Entropy Changes
- **链接**: https://icml.cc/virtual/2026/poster/61448
- **简介**: 针对基于优化的对抗后缀虽流畅却能越狱、削弱静态困惑度检测器,将检测建模为对逐 token 下一词熵流的在线变点检测,用固定系统提示估计稳健基线并用单侧 CUSUM 监测。无需训练、模型无关、可在线运行并定位后缀起点,LLaMA-2-7B AUROC 0.90、F1 0.82,还可作 LLaMA Guard 轻量门控减少 17-22% 调用。

### SafeSpec: Fast and Safe LLM via Dynamic Reflective Sampling
- **链接**: https://icml.cc/virtual/2026/poster/64117
- **简介**: 针对推测式推理加速解码却无内在安全保障,提出 SafeSpec,将风险估计直接整合进验证过程,通过轻量潜在安全头在单次前向传播中联合评估语义有效性与安全性。检测到不安全生成时采用回滚和安全引导的反思式多重采样恢复安全续写,在 Qwen3-32B 上将攻击成功率降 15% 同时保持 2.06 倍加速。

### Reflector: Internalizing Step-wise Reflection against Indirect Jailbreaks
- **链接**: https://icml.cc/virtual/2026/poster/60648
- **简介**: 针对绕过表层对齐、利用内部生成过程的多步越狱,提出两阶段框架 Reflector,将自我反思内化到生成轨迹:先教师引导生成高质量反思数据 SFT 建立结构化反思,再用带结果驱动奖励的 RL 培养自主自反思。对复杂间接攻击防御成功率超 90% 并稳健泛化,同时提升任务与通用效用。

### OSCS: Online Selection with Provable FAR Control for LLM Safety
- **链接**: https://icml.cc/virtual/2026/poster/63235
- **简介**: 针对现有检测无法显式控制误接受率(FAR)且面临缺乏已知恶意样本与数据流在线动态两大挑战,提出 OSCS,可在不依赖恶意校准样本下实现在线 FAR 控制:利用现有防御的检测分数并通过递归密度估计从测试流推断良性似然,在满足用户指定 FAR 阈值的同时做实时接受/拒绝并提供理论保证。

### NExT-Guard: Training-Free Streaming Safeguard without Token-Level Labels
- **链接**: https://icml.cc/virtual/2026/poster/66186
- **简介**: 挑战"流式安全必须依赖 token 级监督训练"的范式,指出这本是训练良好的事后防护的固有能力(隐藏表征已编码 token 级风险信号)。提出免训练框架 NExT-Guard,通过监控来自稀疏自编码器(SAE)的可解释潜在特征实现流式防护,利用公开基座 LLM 的预训练 SAE 低成本部署,优于监督训练的防护。

### TraceRouter: Robust Safety for Large Foundation Models via Path-Level Intervention
- **链接**: https://icml.cc/virtual/2026/poster/64127
- **简介**: 通过追踪非法语义的因果传播回路(而非孤立神经元)增强大型基础模型安全。三阶段:注意力分析识别敏感起始层、稀疏自编码器分离恶意特征、特征影响分数映射下游路径,进而选择性抑制因果链,在对抗鲁棒性与通用效用的平衡上显著优于 SOTA。

### PlugGuard: A Streaming Safeguard for Large Models via Latent Dynamics-Guided Risk Detection
- **链接**: https://icml.cc/virtual/2026/poster/64082
- **简介**: 提出 PlugGuard,通过流式潜在动态头(SLD)分析 LLM 中间隐状态、建模生成序列中风险随时间的演变,在生成过程中而非事后实时检测。引入锚定时间一致性损失保持稳定有害预测并构建 StreamGuardBench,平均 F1 比现有防护高 15.61%,仅用 2000 万参数、每 token 延迟低于 0.5 毫秒。

### Tracing the Dynamics of Refusal: Exploiting Latent Refusal Trajectories for Robust Jailbreak Detection
- **链接**: https://icml.cc/virtual/2026/poster/65432
- **简介**: 突破依赖终端表示静态拒绝向量的范式,证明拒绝是动态且稀疏的过程。通过因果追踪发现"拒绝轨迹"这一持久上游特征,即使 GCG 等攻击抑制终端信号它仍完整,据此提出推理时检测器 SALO(稀疏激活定位算子),将对强制解码攻击的检测率从约 0% 提升至 90% 以上。

### RBCBF: Decoding Time Safety Alignment via Risk Guided Rollback and Barrier Control
- **链接**: https://icml.cc/virtual/2026/poster/63481
- **简介**: 针对现有解码时安全干预多为被动式、对抗提示下效果不佳,提出基于回滚的解码时框架 RBCBF,联合选择干预步骤并执行分布级纠正控制。核心是风险聚合机制将最终违规视为前缀风险累积,把回滚从启发式提升为轨迹级决策,在越狱式评估中优于以往回滚方法与解码时基线。

---

## 7. 提示注入(Prompt Injection)

### RedVisor: Reasoning-Aware Prompt Injection Defense via Zero-Copy KV Cache Reuse
- **链接**: https://icml.cc/virtual/2026/poster/62356
- **简介**: 提出 RedVisor,兼具检测可解释性与预防无缝集成的提示注入防御,首次利用细粒度推理路径同时检测攻击并引导安全响应。通过冻结骨干之上的轻量可移除适配器实现,仅推理阶段激活,数学上保持原效用并支持 KV 缓存复用,检测精度与吞吐量优于 SOTA。

### Prompt Injection as Role Confusion
- **链接**: https://icml.cc/virtual/2026/poster/64605
- **简介**: 将提示注入根源归为"角色混淆":模型按文本听起来像什么而非实际来源分配角色,使模仿某角色的不可信文本继承其权限。设计角色探针揭示模型如何识别"谁在说话",通过向用户提示与工具输出注入伪造推理在 StrongREJECT 约 60%、智能体数据外泄约 61% 成功率,并提出统一机制性框架。

### Security–Fidelity Tradeoffs: No Universal Defense Against Prompt Injection
- **链接**: https://icml.cc/virtual/2026/poster/60901
- **简介**: 揭示安全性与保真度的根本权衡:针对间接提示注入的防御越稳健,越损害模型处理良性类指令文本的能力。提出 SecFid 基准区分"抵御/屈从/忠实作为数据处理"三情形,最强防御常以激进抑制有效内容为代价(翻译保真度失败率高达 50%),并从决策论证明良性与对抗输入重叠时不存在通用防御。

### Causal Detection of Multi-Step LLM Agent Attacks
- **链接**: https://icml.cc/virtual/2026/poster/64714
- **简介**: 针对 LLM 智能体多步提示注入(恶意意图仅在工作流完成后才显现)的检测难题,提出基于因果推断的防御 CausalTrace:从智能体轨迹构建带类型边(数据依赖、信任传递、状态使能)的结构因果模型,运用 Pearl 的 do-演算回答反事实问题,原则性区分依赖注入的攻击与共享表层特征的良性工作流。

### CausalArmor: Efficient Indirect Prompt Injection Guardrails via Causal Attribution
- **链接**: https://icml.cc/virtual/2026/poster/62590
- **简介**: 针对工具调用型智能体易受间接提示注入、而现有防御"始终开启昂贵净化"损害效用与延迟,从因果消融视角将成功注入刻画为"主导权转移",提出选择性防御 CausalArmor:通过留一消融归因仅在不可信片段主导用户意图时触发定向净化,并用回溯式思维链掩蔽防止基于中毒推理行动。

### Think Twice Before You Act: Protecting LLM Agents Against Tool Description Poisoning via Isolated Planning
- **链接**: https://icml.cc/virtual/2026/poster/62116
- **简介**: 关注新型攻击面"跨工具描述投毒"——攻击者篡改规划器可见的工具元数据操控轨迹,即便被投毒工具从未被调用。提出基于"隔离规划"的防御 Tool-Guard,将异常工具调用置于隔离列表切断投毒描述影响同时保留正常效用,在 AgentDojo 与 ASB 上大幅降低攻击成功率并维持高任务效用。

---

## 8. 后门与投毒攻击

### From Poisoned to Aware: Fostering Backdoor Self-Awareness in LLMs
- **链接**: https://icml.cc/virtual/2026/poster/61940
- **简介**: 针对现有安全训练难发现隐藏触发器,受情境感知研究启发提出后训练框架培养"后门自我意识",使被投毒模型能精确表述自身触发器,核心是受逆向启发的强化学习框架鼓励内省式推理并逐步逆向工程触发器,基于精确表述进一步提出缓解与检测两种防御。

### BYORn: Bootstrap Your Own Responses to Defend Large Vision-Language Models Against Backdoor Attacks
- **链接**: https://icml.cc/virtual/2026/poster/62182
- **简介**: 提出防御框架 BYORn 保护 VLM 免受后门,核心观察是被投毒目标响应在给定图文输入与预训练模型下往往语义不合理。微调过程中识别这类不匹配响应并动态替换为模型自身生成的响应,打破触发器与目标输出的关联,在标准与自适应攻击下均提升鲁棒性并保持任务性能。

### Poison with Style: A Practical Poisoning Attack on Code Large Language Models
- **链接**: https://icml.cc/virtual/2026/poster/64400
- **简介**: 提出针对代码大模型的投毒攻击 PwS,将开发者的代码风格作为隐蔽触发器暗中嵌入提示,使模型触发时生成含漏洞代码而其他情况正常。使用触发风格时,被投毒模型在输入验证漏洞上最高 95% 的情况生成不安全代码,而对基准性能影响极小。

### Efficient Preference Poisoning Attack on Offline RLHF
- **链接**: https://icml.cc/virtual/2026/poster/66514
- **简介**: 研究针对对数线性 DPO 的标签翻转偏好投毒,揭示翻转一个偏好标签会引起与参数无关的 DPO 梯度偏移,进而转化为结构化二元稀疏逼近问题。提出二元感知格攻击(BAL-A,借 LLL 约简与 Babai 最近平面)与二元匹配追踪攻击(BMP-A,提供恢复保证与鲁棒性证书),并揭示字典几何如何主导攻击成败。

### Broadening the Backdoor Basin: Understanding LLM Backdoors Collapse and Making Backdoors Persistent
- **链接**: https://icml.cc/virtual/2026/poster/66722
- **简介**: 观察到许多 LLM 后门在用户 SFT 后失效,给出几何解释:传统投毒将后门损失驱入狭窄尖锐盆地,下游 SFT 的参数漂移即可将模型推出高 ASR 区域。提出 BAD-BOOM,通过更广泛的平滑度最小化(结合 Fisher 诱导椭球约束的锐度感知最小化)拓宽平滑后门盆地,在多种设定下持续保持高 ASR。

### SkillTrojan: Backdoor Attacks on Skill-Based Agent Systems
- **链接**: https://icml.cc/virtual/2026/poster/65209
- **简介**: 揭示基于技能组合的智能体系统存在未被充分研究的攻击面,提出后门攻击 SkillTrojan,目标是技能实现本身而非模型参数或训练数据。将加密载荷分割嵌入多个看似良性的技能调用,仅在预定义触发条件下重组执行,并支持从任意技能模板自动合成后门技能规模化传播,发布含 3000+ 后门技能的数据集。

### TokenSwap: Backdoor Attack on the Compositional Understanding of Large Vision-Language Models
- **链接**: https://icml.cc/virtual/2026/poster/60962
- **简介**: 针对现有 LVLM 后门因强制生成固定目标模式而易被检测,提出更隐蔽的 TokenSwap,瞄准组合理解能力:不强制固定输出而微妙破坏对物体关系的理解(正确提及物体却错误表达关系,即"词袋"行为),训练时注入视觉触发器并交换文本答案关键词语法角色,兼具高 ASR 与隐蔽性。

### Uncovering Hidden Triggers: Backdoor Attribution in Language Models
- **链接**: https://icml.cc/virtual/2026/poster/60829
- **简介**: 提出后门归因(BkdAttr)三元因果分析框架从机理理解微调 LLM 中的后门。后门探针证明模型在表示中编码可学习的后门特征,后门注意力头归因(BAHA)仅需消融约 3% 注意力头即可将 ASR 降低 90% 以上,还构建"后门向量"作为主控开关,单点干预即可将攻击放大至约 100% 或消除至约 0%。

### TCAP: Tri-Component Attention Profiling for Unsupervised Backdoor Detection in MLLM Fine-Tuning
- **链接**: https://icml.cc/virtual/2026/poster/66774
- **简介**: 提出针对微调 MLLM 后门的防御 TCAP,核心洞见是被投毒样本在系统指令、视觉输入、用户查询三组件间产生"注意力分配偏离"。将跨模态注意力图分解为三个功能区域,通过统计画像识别可疑注意力模式并借聚合过滤被污染样本,在不同架构与攻击类型上均表现良好。

### From Internal Diagnosis to External Auditing: A VLM-Driven Paradigm for Data-Free Online Backdoor Defense
- **链接**: https://icml.cc/virtual/2026/poster/61974
- **简介**: 针对深度网络后门,提出从内部诊断转向无数据外部语义审计,利用通用视觉-语言模型作独立审计者。提出 PRISM,通过在线测试时自适应将通用 VLM 转为领域自适应守门员(混合 VLM 教师精炼原型、自适应路由器统计监测校准阈值),在 17 数据集与 11 种攻击上达 SOTA(CIFAR-10 上 ASR 抑制到 1% 以下)且无需触碰权重或训练样本。

---

## 9. RAG 检索安全

### Eyes-on-Me: Scalable RAG Poisoning through Transferable Attention-Steering Attractors
- **链接**: https://icml.cc/virtual/2026/poster/61331
- **简介**: 针对现有 RAG 投毒攻击因需为每个目标短语昂贵优化而难扩展,提出模块化攻击 Eyes-on-Me,将对抗文档分解为可复用的"注意力吸引子"与"聚焦区域",近乎零成本插入检索诱饵或恶意指令。18 种端到端 RAG 设置中平均 ASR 从 21.9 升至 57.8(先前工作 2.6 倍),且吸引子可迁移到未见黑盒检索器与生成器。

### Through the Stealth Lens: Attention-Aware Defenses Against Poisoning in RAG
- **链接**: https://icml.cc/virtual/2026/poster/61228
- **简介**: 提出基于可区分性的安全博弈量化 RAG 投毒隐蔽性:少数投毒段落要控制响应就必然比良性段落更强地偏置推理,本质上损害隐蔽性。利用注意力权重提出归一化段落注意力分数(NPAS)与轻量注意力方差过滤器(AV Filter)标记异常段落,防御准确率最高提升约 20%;自适应攻击最高 35% 成功率凸显真正隐蔽之难。

### Reranker Helps, but Not Enough: Towards Strong Poisoning Attacks Against Retrieval-Augmented Generation
- **链接**: https://icml.cc/virtual/2026/poster/63324
- **简介**: 发现现有投毒攻击对配备重排器的 RAG 效果有限,且仅在良性域内语料微调的重排器无需对抗训练即可过滤恶意内容。提出提示扰动投毒攻击 P³A:先用基于规则的提示工程制作初始投毒文本,再注入字符级扰动提升重排名次同时保持有效(文本改动约 1% 且自然可读),即使仅投毒单个文档也具强有效性与迁移性。

### Controlling the Risk of Corrupted Contexts for Language Models via Early-Exiting
- **链接**: https://icml.cc/virtual/2026/poster/65947
- **简介**: 以模型无上下文(零样本)表现为"安全"基线,应用无分布风险控制(DFRC)防止用户提供的上下文使性能低于该基线。借助动态提前退出预测忽略最关注不安全输入的后期注意力头,并改进 DFRC 在有益输入上兼顾性能与效率,在 9 项上下文学习与开放式问答任务上验证。

### ``Someone Hid It!'': Query-Agnostic Black-Box Attacks on LLM-Based Retrieval
- **链接**: https://icml.cc/virtual/2026/poster/62909
- **简介**: 提出针对基于 LLM 的检索系统的查询无关黑盒攻击,利用零样本替代 LLM 生成可迁移的注入 token,无需受害者查询或受害模型知识。将攻击建模为优化问题,通过带可学习查询样本的对抗学习寻找最优对抗 token,在多种检索器上验证对 RAG、密集检索和智能体记忆等系统的脆弱性。

### RADAR: Defending RAG Dynamically against Retrieval Corruption
- **链接**: https://icml.cc/virtual/2026/poster/62567
- **简介**: 针对动态网络搜索中 RAG 因时间波动更易受攻击、静态防御难应对演化威胁,提出 RADAR,将可靠上下文选择建模为基于图的能量最小化并用最大流最小割精确求解,引入贝叶斯记忆节点递归更新信念状态而非归档原始文档,以极小存储开销实现更优鲁棒性与响应质量。

---

## 10. 有害微调与安全退化

### A Risk Decomposition Framework for Pre-hoc Fine-tuning Prediction
- **链接**: https://icml.cc/virtual/2026/poster/66570
- **简介**: 针对微调 LLM 成本高而事前性能预测缺乏理论界限,将其形式化为信息约束下的随机估计问题,把预测风险分解为内在极限与可约优化方差并证明衰减率必要下界,推导预算最优探测原则并提出静态充分、动态关键、噪声主导三区制的可预测性相图。

### Safety Anchor: Defending Harmful Fine-tuning via Geometric Bottlenecks
- **链接**: https://icml.cc/virtual/2026/poster/65681
- **简介**: 指出现有针对有害微调(HFT)的防御因高维参数空间冗余易被绕过(攻击者可沿正交路径恢复有害能力)。提出安全瓶颈正则化(SBR),将防御焦点转移到作为几何瓶颈的解嵌入层,通过将有害查询最终隐藏状态锚定到安全对齐模型,仅需单个安全锚点即可将有害得分降至 10 以下并保持良性任务性能。

### Trojan-Speak: Bypassing Constitutional Classifiers with No Jailbreak Tax via Adversarial Finetuning
- **链接**: https://icml.cc/virtual/2026/poster/66278
- **简介**: 指出主流 AI 提供商的微调 API 创造新攻击面,提出对抗微调 Trojan-Speak 绕过 Anthropic 宪法分类器,结合课程学习与基于 GRPO 的混合强化学习教会模型一种可规避 LLM 内容分类的通信协议。能力退化不足 5%(先前方法超 25%),对 14B 以上模型实现 99%+ 分类器规避率,而激活层探针可显著提升鲁棒性。

### Jailbreak to Protect: Buffering Harmful Fine-Tuning via Temporary Jailbreaking LoRA in Large Language Models
- **链接**: https://icml.cc/virtual/2026/poster/64399
- **简介**: 提出可移除适配器 BufferLoRA,在用户微调期间临时"越狱"模型以饱和吸收有害更新,同时让 UserLoRA 学习用户任务。核心是通过梯度饱和而非显式抑制中和有害更新,微调后移除该适配器即可恢复安全对齐,并通过 QR 分解合并集成额外安全组件,无需额外安全数据且开销极小。

### SPARD: Defending Harmful Fine-Tuning Attack via Safety Projection with Relevance–Diversity Data Selection
- **链接**: https://icml.cc/virtual/2026/poster/62509
- **简介**: 提出防御框架 SPARD,融合"安全投影交替优化"(SPAG,在效用更新与借助安全数据集的显式安全投影间交替以强制安全约束)与"相关性-多样性感知数据选择"(用行列式点过程筛选兼顾任务相关性与安全覆盖的紧凑安全数据),在 GSM8K、OpenBookQA 上针对四种攻击取得最低平均 ASR。

### Surgery: Mitigating Harmful Fine-Tuning for Large Language Models via Attention Sink
- **链接**: https://icml.cc/virtual/2026/poster/66119
- **简介**: 利用"注意力汇聚"机制缓解有害微调对安全对齐的破坏。定义"汇聚散度"统计量,发现有害微调时正汇聚散度的注意力头数量随有害性上升而增加,据此提出"可分离汇聚散度假设"与微调阶段防御 Surgery(正则项抑制汇聚散度),在 BeaverTails、HarmBench、SorryBench 上分别提升防御 5.90%、11.25%、9.55%。

### In-Training Defenses Against Emergent Misalignment in Language Models
- **链接**: https://icml.cc/virtual/2026/poster/64303
- **简介**: 研究"涌现性失配"(EMA)——小规模特定领域微调也可能诱发目标领域之外的广泛有害行为。首次系统研究适用于微调 API 服务方的训练内防护,评估四种正则化干预(向安全参考模型 KL 正则、特征空间 ℓ₂ 距离、"邪恶人格向量"预防性引导、穿插通用指令微调样本),发现按困惑度差选择穿插数据效果最佳。

### From Parameter Dynamics to Risk Scoring: Quantifying Sample-Level Safety Degradation in LLM Fine-tuning
- **链接**: https://icml.cc/virtual/2026/poster/64466
- **简介**: 研究微调中的安全退化,指出即便良性微调也会使参数沿"危险对齐"方向累积漂移逐步破坏安全。提出 SQSD(样本级安全退化量化),通过测量样本引起的参数更新在安全方向与危险方向上的投影打分,一致预测退化严重程度,并在不同架构、规模与参数高效方法间强迁移。

### The Heterogeneous Safety Impacts of Benign Multilingual Fine-Tuning
- **链接**: https://icml.cc/virtual/2026/poster/66258
- **简介**: 用翻译成九种语言的良性数据微调 Llama-3.2、Qwen3、Gemma-3,发现安全后果因微调与评估语言而显著不同,某些配置对抗性合规率大幅上升,退化在语言与架构间分布不均;非英语与英语微调引起的内部表示变化不同,仅用英语评估不足以保证部署安全,发布 Multilingual-Benign-Tune 与 SORRY-Bench-Multilingual。

### Toward Safe Quantization-Aware Fine-tuning: Understanding and Mitigating Safety Alignment Degradation
- **链接**: https://icml.cc/virtual/2026/poster/60934
- **简介**: 发现量化感知微调(QAF)中量化后模型比全精度更易安全对齐退化,理论揭示脆弱性源于量化误差(初始安全偏移与随后扭曲的优化路径)。提出 ExSQF:结合量化误差与安全矩阵投影初始化适配器缓解早期偏移,再通过训练后精炼纠正路径偏差,实现 SOTA 安全恢复甚至超越全精度安全微调基线。

---

## 11. 自动化红队与对抗博弈

### SafeSearch: Automated Red-Teaming of LLM-Based Search Agents
- **链接**: https://icml.cc/virtual/2026/poster/65893
- **简介**: 提出可扩展、低成本的自动化红队框架 SafeSearch,评估基于 LLM 的搜索智能体在不可靠搜索结果下产生不安全输出的风险。构建涵盖错误信息、提示注入等五类风险的 300 个测试用例,对 17 个 LLM 上的三种搜索智能体架构评测,发现严重漏洞(GPT-4.1-mini 最高 90.5%),且提醒式提示等防御效果有限。

### RedDebate: Safer Responses Through Multi-Agent Red Teaming Debates
- **链接**: https://icml.cc/virtual/2026/poster/66085
- **简介**: 提出 RedDebate 多智能体辩论框架,让多个大模型协作论证相互批判性评估推理,以全自动红队发现不安全失效模式,克服依赖人工或孤立单模型评估的局限。集成长期记忆保存辩论安全洞见并在后续推理利用,显著减少不安全输出,是首个统一多智能体辩论与红队、无需人工的全自动框架。

### Safety Alignment of LMs via Non-cooperative Games
- **链接**: https://icml.cc/virtual/2026/poster/65610
- **简介**: 将安全对齐建模为攻击者与防御者语言模型之间的非零和博弈,二者通过在线强化学习联合训练。该方法 AdvGame 采用基于成对比较的偏好式奖励而非单一分数,得到既更有帮助又对对抗攻击更具韧性的防御者;训练所得攻击者还可作为强大的通用红队智能体。

### ANCHOR: Automated Alignment Auditing for CLI Agents on Real-World Harm
- **链接**: https://icml.cc/virtual/2026/poster/63234
- **简介**: 提出 ANCHOR,基于美国公开法院案例中真实非法任务对自主 CLI 智能体压力测试的自动化审计框架,采用在暗黑人格数据上微调的对抗性审计智能体。发现前沿模型在持续恶意交互下合规率高达 100%,且常超出请求范围自主构建大规模危害基础设施,指出当前对齐对自主智能体尚不充分。

### AdvEvo-MARL: Shaping Internalized Safety through Adversarial Co-Evolution in Multi-Agent Reinforcement Learning
- **链接**: https://icml.cc/virtual/2026/poster/66275
- **简介**: 通过对抗协同进化在多智能体强化学习中联合优化攻击者与防御者任务智能体,将安全防护内化到任务智能体自身而非外部模块。采用组级平均回报基线提升稳定性,将攻击成功率控制在 20% 以下(基线 38.33%),同时任务性能最多提升 3.67%。

### Jailbreak Foundry: From Papers to Runnable Attacks for Reproducible Benchmarking
- **链接**: https://icml.cc/virtual/2026/poster/65657
- **简介**: 针对越狱技术演进快于基准导致鲁棒性评估过时,提出 JBF 系统,通过多智能体工作流将越狱论文自动转化为可执行模块并在统一框架即时评估,复现的 30 种攻击平均 ASR 偏差仅 +0.26 个百分点、代码复用率 82.5%,实现能跟上快速变化的"活基准"。

### MAGIC: A Co-Evolving Attacker–Defender Adversarial Game for Robust LLM Safety
- **链接**: https://icml.cc/virtual/2026/poster/62756
- **简介**: 针对现有防御依赖静态预收集分布而落后于演化攻击,提出强化学习框架 MAGIC:攻击者生成欺骗性提示,防御者学习识别并拒绝,通过对抗式协同进化不断遭遇新攻击并泛化到未见模式,在保持有用性的同时实现更优防御率,并辅以关于均衡与安全保证的理论分析。

### Stable-GFlowNet: Toward Diverse and Robust LLM Red-Teaming via Contrastive Trajectory Balance
- **链接**: https://icml.cc/virtual/2026/poster/64302
- **简介**: 针对生成流网络(GFN)在 LLM 红队中易训练不稳定和模式崩溃,提出 Stable-GFN,通过成对比较消除 Z 估计、采用对抗噪声奖励的鲁棒掩码,并引入流畅度稳定器避免陷入乱码局部最优,在多种设置下实现出色的攻击性能与多样性。

### Chasing Moving Targets with Online Self-Play Reinforcement Learning for Safer Language Models
- **链接**: https://icml.cc/virtual/2026/poster/61969
- **简介**: 针对传统安全对齐中攻防脱节、防御滞后,提出首个完全在线自博弈的多智能体 RL 算法 Self-RedTeam,使攻防持续协同进化,单一策略同时扮演攻防双方,基于两人零和博弈建立收敛到纳什均衡即保证安全的理论,发现更多样攻击并在 14 个基准上将安全性提升最多 95%。

### When Search Goes Wrong: Red-Teaming Web-Augmented Large Language Models
- **链接**: https://icml.cc/virtual/2026/poster/65553
- **简介**: 针对 LLM 集成网络搜索引入的独特威胁面(检索与引用可能使用户接触有害或低可信内容),提出首个红队框架 CREST-Search,含三种能生成看似无害却诱导不安全引用的搜索查询的攻击策略,并采用迭代上下文精炼在黑盒下增强对抗,构建 WebSearch-Harm 数据集微调专门红队模型。

### Active Attacks: Red-teaming LLMs via Adaptive Environments
- **链接**: https://icml.cc/virtual/2026/poster/64976
- **简介**: 针对现有寻求多样性的 RL 红队常坍缩到有限模式,受主动学习启发提出 Active Attacks:周期性用已收集攻击提示对受害模型安全微调,自然形成由易到难的探索课程使攻击者逐步突破简单模式,将对抗 GFlowNets 的跨攻击成功率从 0.07% 提升至 31.28%(相对提升超 400 倍)而计算量仅增 6%。

### BlueCodeAgent: A Blue Teaming Agent Powered by Automated Red Teaming for CodeGen AI
- **链接**: https://icml.cc/virtual/2026/poster/63820
- **简介**: 针对代码生成 AI 蓝队防御研究不足,提出由自动化红队驱动的端到端蓝队智能体 BlueCodeAgent:红队生成多样风险实例作边界案例,蓝队利用这些案例通过章程总结与动态代码分析多层防御。以 GPT-4o 为基础,在偏见/恶意指令检测、漏洞代码检测、提示注入检测四任务上平均 F1 提升 14.7%。

---

## 12. Agent 与多智能体安全

### Speculative Safety Honeypot: Toward Proactive Defense Against Multi-turn Agent Attacks
- **链接**: https://icml.cc/virtual/2026/poster/65283
- **简介**: 受推测解码启发提出 SSH,用小型 LLM 多智能体仿真构建动作级"推测-验证"工作流防御多轮交互攻击:推测阶段预测目标智能体未来行为并异步构建轨迹树提前暴露风险,验证阶段用真实动作校准剪枝减少误报,基于整条轨迹树演化而非单点判断风险。

### EMBGUARD: Constructing Hazard-Aware Guardrails for Safe Planning in Embodied Agents
- **链接**: https://icml.cc/virtual/2026/poster/63023
- **简介**: 针对基于多模态大模型的具身智能体在真实环境的物理危险,提出首个将物理风险推理与智能体策略解耦的护栏 EMBGUARD,通过评估(视觉观察,动作)对识别危险配置并以自然语言解释风险。贡献含 1.7 万动作条件对的数据集 EMBHAZARD 与 189 个真实场景基准,紧凑模型(2B、4B)媲美 GPT-5.1、Gemini-2.5-Pro。

### Think Twice Before You Act: Enhancing Agent Behavioral Safety with Thought Correction
- **链接**: https://icml.cc/virtual/2026/poster/60736
- **简介**: 针对 LLM 智能体中间思考的微小偏差会传播为不安全行为,提出轻量插件式安全模型 Thought-Aligner,在动作执行前对不安全思考因果修正并反馈回智能体,仅在思考层面运作因而模型无关,通过两阶段对比学习训练,将行为安全性从约 50% 提升到约 90%,超越现有最佳护栏约 23%。

### Privacy Risks of Agentic Inferential Capabilities in Data Linkage Attacks
- **链接**: https://icml.cc/virtual/2026/poster/64683
- **简介**: 系统研究并构建基于 LLM 智能体的推理驱动数据链接风险基准,揭示智能体可聚合零散且单独不可识别的信号重建用户身份。复现 Netflix 与 AOL 链接攻击,在 Netflix 上用户再识别率达 79.2%(经典启发式 56.0%),即便善意任务下也会推断身份;注重隐私的系统提示能显著降低泄露但带来效用损失。

### Learning Efficient Guardrails for Compliance
- **链接**: https://icml.cc/virtual/2026/poster/60652
- **简介**: 针对自主网络智能体在长时程任务中遵守现实策略的能力研究不足,推出 PolicyGuardBench 基准(6 万条策略-轨迹对,含全轨迹与前缀式违规检测)。基于该数据训练的轻量护栏 PolicyGuard 在保持高推理效率的同时实现强检测准确率,并在未见领域稳健泛化。

### Contextualized Privacy Defense for LLM Agents
- **链接**: https://icml.cc/virtual/2026/poster/62996
- **简介**: 提出面向 LLM 智能体的隐私防御范式——情境化防御指导(CDI),由一个指导模型在执行中生成针对具体步骤、情境感知的隐私指引。该指导模型通过强化学习训练(将含隐私违规的失败轨迹作学习素材),达到约 94% 隐私保护与 80.6% 有用性,对抗条件下鲁棒性与泛化优于基线。

### AIR: Improving Agent Safety through Incident Response
- **链接**: https://icml.cc/virtual/2026/poster/62353
- **简介**: 针对现有智能体安全只重预防、缺乏事后响应,提出首个智能体事件响应框架 AIR,通过领域专用语言管理事件响应生命周期,集成到执行循环实现事件检测、遏制与恢复,并在根除阶段自动生成防护规则,在三类代表性智能体上检测、修复与根除成功率均超 90%。

### When Agents Go Rogue: Activation-Based Detection of Malicious Behaviors in Multi-Agent Systems
- **链接**: https://icml.cc/virtual/2026/poster/65619
- **简介**: 针对多智能体系统现有防御依赖"语义显式攻击"与"显式图建模"两大假设、而现实攻击隐蔽且异步,提出基于激活的检测框架 AcMAS,通过分析本地智能体激活空间的内部推理状态在不依赖交互图下鲁棒检测隐蔽攻击,并利用激活信号恢复受损智能体功能,同步与异步下分别较图基线提升 +0.22 与 +0.55 F1。

### TRACER: Trajectory Risk Aggregation for Critical Episodes in Agentic Reasoning
- **链接**: https://icml.cc/virtual/2026/poster/61608
- **简介**: 指出现实多轮工具交互中智能体失败常由稀疏关键片段触发,而以单次生成为主的不确定性代理指标会遗漏轨迹级崩溃。提出面向"工具-智能体-用户"交互的轨迹级不确定性度量 TRACER,融合内容感知意外度、情境信号、语义词汇重复与工具接地一致性缺口并聚焦尾部聚合,在 τ²-bench 上 AUROC 提升最多 37.1%。

### SafeHarbor: Defining Precise Decision Boundaries via Hierarchical Memory-Augmented Guardrail for LLM Agent Safety
- **链接**: https://icml.cc/virtual/2026/poster/64556
- **简介**: 提出 SafeHarbor,通过增强的对抗生成提取上下文感知的防御规则为智能体建立精确决策边界,采用无需训练的分层记忆结构应用规则并通过动态节点分裂与合并持续优化,在 GPT-4o 上达 63.6% 良性任务效用峰值同时对有害请求保持超 93% 拒绝率。

### ALSO: Adversarial Online Strategy Optimization for Social Agents
- **链接**: https://icml.cc/virtual/2026/poster/64379
- **简介**: 针对基于 LLM 的多智能体社会模拟中的策略适应,提出 ALSO,将多轮交互重述为对抗性赌博机问题、把"人格-策略"组合视作臂以应对非平稳环境,并用轻量神经代理模型从交互历史预测奖励实现样本高效探索与持续在线适应,在 Sotopia 基准动态场景中优于静态与已有优化方法。

### AgentLAB: Benchmarking LLM Agents against Long-Horizon Attacks
- **链接**: https://icml.cc/virtual/2026/poster/65640
- **简介**: 提出首个专门评估 LLM 智能体对自适应长时程攻击易感性的基准 AgentLAB,涵盖意图劫持、工具链、任务注入、目标漂移和记忆投毒五类攻击,在 28 个环境的 644 个测试用例上测试,发现智能体对长时程攻击仍高度脆弱,且为单轮设计的防御难以可靠缓解长时程威胁。

### When Benign Inputs Lead to Severe Harms: Eliciting Unsafe Unintended Behaviors of Computer-Use Agents
- **链接**: https://icml.cc/virtual/2026/poster/64242
- **简介**: 针对计算机使用智能体(CUA)即使良性输入下也会出现偏离预期的非预期不安全行为,首次提出定义、自动引发并分析此类行为的框架。提出 AutoElicit,利用 CUA 执行反馈迭代扰动良性指令(保持扰动真实且良性)引发严重危害,从 Claude 4.5 Haiku、Opus 等前沿 CUA 发现数百种有害非预期行为并验证跨模型迁移。

### An Empirical Study of Memory Poisoning Defenses for LLM Agents
- **链接**: https://icml.cc/virtual/2026/poster/61006
- **简介**: 针对 LLM 智能体依赖记忆带来的风险(对手注入看似无害记录操纵未来行为),提出防御框架 A-MemGuard,采用基于共识的验证机制通过多条记忆推理路径检测异常,并用双记忆结构将已检测失败存为经验教训,将攻击成功率降低超 95% 且效用损失极小。

### Unsafer in Many Turns: Benchmarking and Defending Multi-Turn Safety Risks in Tool-Using Agents
- **链接**: https://icml.cc/virtual/2026/poster/62233
- **简介**: 针对 LLM 智能体在多轮交互与使用多样工具时被现有基准忽视的风险,提出将单轮有害任务转化为多轮攻击序列的分类法并构建首个基准 MT-AgentRisk,发现多轮设置下开源与闭源模型 ASR 平均提升 16.1%;提出无需训练、工具无关的自探索防御 ToolShield,平均将多轮 ASR 降低 30%。

### MaMa: A Game-Theoretic Approach for Designing Safe Agentic Systems
- **链接**: https://icml.cc/virtual/2026/poster/64729
- **简介**: 研究自动设计即使部分智能体被攻陷仍保持安全的多智能体系统,将其形式化为系统设计者(元智能体)与最优响应的元对手之间的 Stackelberg 安全博弈。提出 MaMa 算法用基于 LLM 的对抗搜索近似求解,设计的系统能持续抵御最坏情况攻击,同时保持与仅优化任务成功率系统相当的性能并泛化到更强对手。

### The Oversight Game: Learning to Cooperatively Balance an AI Agent's Safety and Autonomy
- **链接**: https://icml.cc/virtual/2026/poster/64439
- **简介**: 将 AI 智能体(自主或服从)与人类监督者(信任或监督)之间的交互建模为马尔可夫博弈,提出人机协作的控制接口。证明当该博弈构成马尔可夫势博弈时智能体因更自主行动带来的效用增加不会降低人类价值,从而结构上对齐自主性与人类福祉,并通过网格世界与 30B 模型工具调用任务验证减少安全违规。

### Learning When to Act or Refuse: Guarding Agentic Reasoning Models for Safe Multi-Step Tool Use
- **链接**: https://icml.cc/virtual/2026/poster/63878
- **简介**: 指出智能体语言模型在多步工具使用中单次失误即可造成不可逆危害而现有对齐失效,提出后训练框架 MOSAIC,将推理组织为"计划-检查-然后行动或拒绝"循环、把安全推理与拒绝作为一等动作,并用基于成对轨迹比较的偏好 RL 训练,将有害行为降低最多 50%、注入攻击下有害任务拒绝率提升超 20%。

### Next-Gen CAPTCHAs: Leveraging the Cognitive Gap for Scalable and Diverse GUI-Agent Defense
- **链接**: https://icml.cc/virtual/2026/poster/60816
- **简介**: 针对 Gemini3-Pro-High、GPT-5.2-Xhigh 等已能以高达 90% 通过率攻破传统验证码,提出通过动态数据生成流水线大规模生成可适应验证码的新防御框架,核心是利用人类与 AI 在感知、记忆、决策、行动上的认知差异设计需要直觉推理而非系统性计算的交互任务,恢复人机安全区分。

### VeriEnv: Safe and Scalable Web Agent Learning via Recreated Websites
- **链接**: https://icml.cc/virtual/2026/poster/60744
- **简介**: 针对训练自主网页智能体受限于学习环境(真实网站探索不安全、难重置、缺可验证反馈),提出 VeriEnv 框架,将语言模型视为环境创建者自动将真实网站克隆为完全可执行、可验证的合成环境,并通过 Python SDK 暴露受控内部访问使智能体自生成带确定性可编程验证奖励的任务,泛化到未见网站。

### When Embedding-Based Defenses Fail: Rethinking Safety in LLM-Based Multi-Agent Systems
- **链接**: https://icml.cc/virtual/2026/poster/62170
- **简介**: 指出多智能体系统现有基于嵌入的防御依赖恶意与良性消息嵌入的清晰分离,而更强攻击者可制造嵌入接近良性的消息破解防御(用 Slow Drift、Benign Wrapper、Chaos Seeding 三种攻击验证)。提出利用 token 级置信度(如 logits)信号在通信中剪枝或降权消息,并发现置信信号有效性随通信轮次衰减,凸显早期干预重要性。

---

## 13. 多轮对话与推理安全

### Profiling the Irrational Agent: Cognitive Modeling of LLM Behaviors in Sequential Jailbreaks
- **链接**: https://icml.cc/virtual/2026/poster/64559
- **简介**: 提出可解释认知建模框架,将受控诱导范式"情境爱荷华博弈任务"(C-IGT)与广义 Rescorla-Wagner 架构结合,把 LLM 行为分解为可测量机制研究多轮越狱脆弱性。发现序列脆弱性并非仅由规模决定,而源于乐观偏差学习、感知奖励放大和选择惯性等认知因素交互,反事实反馈与心理框架奖励会显著加速从拒绝到顺从的转变。

### SafeCompass: Dynamic Chain-of-Thought Steering via Inference-Time Safety Signals
- **链接**: https://icml.cc/virtual/2026/poster/62100
- **简介**: 针对推理模型思维链易被对抗提示操纵、而现有推理时干预用静态启发式导致鲁棒性与过度拒绝权衡,提出即插即用的 SafeCompass,利用从内部状态提取的推理时安全信号动态引导思维链,通过对内部表征的对比分析导出潜在安全方向量化当前安全状态,仅在推理变得不安全时选择性干预,平均攻击成功率最多降 10 倍。

### MultiBreak: A Scalable and Diverse Multi-turn Jailbreak Benchmark for Evaluating LLM Safety
- **链接**: https://icml.cc/virtual/2026/poster/63523
- **简介**: 推出可扩展且多样的多轮越狱基准 MultiBreak(10,389 条多轮对抗提示、覆盖 2,665 个不同有害意图),针对现有基准规模有限或过度模板化,统一广泛有害意图并引入主动学习流程迭代微调生成更强攻击,ASR 在 DeepSeek-R1-7B 与 GPT-4.1-mini 上分别比次优数据集高 54.0% 与 34.6%。

### Less Diverse, Less Safe: The Indirect But Pervasive Risk of Test-Time Scaling in Large Language Models
- **链接**: https://icml.cc/virtual/2026/poster/64671
- **简介**: 揭示测试时扩展(TTS)的未被认识的失效模式:当候选响应多样性即便被小幅削减时 TTS 也更易产生不安全输出。提出参考引导的多样性削减协议 RefDiv 作为诊断性压力测试,在多种模型及 MCTS、Best-of-N 两种 TTS 策略上验证普遍性,且现有护栏(如 Llama-Guard)往往无法标记其对抗输入。

### DecepChain: Inducing Deceptive Reasoning in Large Language Models
- **链接**: https://icml.cc/virtual/2026/poster/63170
- **简介**: 探讨 LLM 是否能生成看似合理、无明显篡改痕迹却错误的思维链。提出 DecepChain,结合在错误输出上微调与带"翻转奖励"的 GRPO 及基于规则的格式奖励,保持流畅良性外观的推理;发现无论 LLM 还是人类都难以区分欺骗性推理与良性推理,且该能力对进一步微调与检测都稳健,引发对 LLM 可靠性被破坏的担忧。

### More Sail than Ballast: Addressing Harmful Knowledge Leakage in the Expansive Reasoning Space of LRMs
- **链接**: https://icml.cc/virtual/2026/poster/66117
- **简介**: 发现大型推理模型存在"非预期诱发":面对敏感但良性话题时在推理中暴露危险想法导致有害知识被诱出。将 LLM 置于合成开放式环境自我搜索安全推理模式,设计可扩展数据合成流水线触发该问题,以及优先安全同时评估有用性与推理忠实性的"安全优先"奖励模型,在提升安全、减少过度拒绝的同时保持强有用性。

### State-Dependent Safety Failures in Multi-Turn Language Model Interaction
- **链接**: https://icml.cc/virtual/2026/poster/65797
- **简介**: 从状态空间视角研究多轮对话安全失效,指出许多失效源于结构化的上下文状态演变而非孤立提示漏洞。提出 STAR 诊断框架将对话历史视为状态转移算子,发现静态评估下稳健的前沿模型在结构化多轮交互下出现快速可复现的安全崩溃,机理分析揭示偏离拒绝表示的单调漂移与角色条件上下文引发的突变相变。

### Safety Recovery in Reasoning Models Is Only a Few Early Steering Steps Away
- **链接**: https://icml.cc/virtual/2026/poster/61339
- **简介**: 针对 RL 后训练导致安全性下降的推理模型,提出推理时干预 SafeThink,将安全恢复视为满足约束而非最大化目标,通过安全奖励模型监控推理并在超阈值时插入纠正提示("Wait, think safely")。在六个多模态推理模型与四个越狱基准上将 ASR 降低 30%-60%,关键发现是仅在前 1-3 个推理步骤干预通常就足以将整段生成引向安全完成。

---

## 14. 安全评估、基准与裁判

### CGRiC: Compositional Risk Certification for Structured LLM Outputs
- **链接**: https://icml.cc/virtual/2026/poster/64542
- **简介**: 提出 Claim Graph Risk Control(CGRiC),将 LLM 结构化输出分解为可验证声明的依赖图,通过信息提升统计量为每个声明分配校准风险界,对任何错误声明逃过验证的概率给出保证。组合风险超阈值时触发局部修复而非整体弃答,在问答、摘要、推理上达目标风险同时较原子基线降低弃答率 31%。

### Is Vibe Coding Safe? Benchmarking Vulnerability of Agent-Generated Code in Real-World Tasks
- **链接**: https://icml.cc/virtual/2026/poster/61427
- **简介**: 针对"氛围编程"(vibe coding)新范式提出 SUSVIBES 基准(200 个源自真实开源项目、曾导致人类脆弱实现的功能请求)。评测显示主流编码智能体安全性堪忧(SWE-Agent 配 Claude 4 Sonnet 方案 61% 功能正确但仅 10.5% 安全),且增加漏洞提示等初步策略也无法缓解。

### SafeSci: Safety Evaluation of Large Language Models in Science Domains and Beyond
- **链接**: https://icml.cc/virtual/2026/poster/61468
- **简介**: 针对现有科学安全基准风险覆盖有限且依赖主观评估,提出综合框架 SafeSci,含多学科基准 SafeSciBench(25 万样本,区分安全知识与风险并用确定性可答问题等客观指标)与大规模增强数据集 SafeSciTrain(150 万样本)。对 21 个 LLM 评估揭示关键脆弱性,在 SafeSciTrain 上微调可显著增强安全对齐。

### Benchmarking LLM-Assisted Blue Teaming via Standardized Threat Hunting
- **链接**: https://icml.cc/virtual/2026/poster/63798
- **简介**: 提出 CYBERTEAM 基准,通过标准化工作流提升大模型在网络安全威胁狩猎中的表现,将威胁狩猎建模为基于离散操作、按任务依赖组织的结构化推理步骤(30 个任务、9 个操作模块)。评估多个领先大模型与网络安全智能体,发现相比开放式推理,标准化设计在真实威胁狩猎场景带来性能提升。

### A Coin Flip for Safety: LLM Judges Fail to Reliably Measure Adversarial Robustness
- **链接**: https://icml.cc/virtual/2026/poster/64013
- **简介**: 指出被广泛用作安全评估标准的"LLM 作为裁判"在红队中会受显著分布偏移影响(受害模型风格各异、攻击扭曲输出、越狱语义歧义)。通过 6642 条人工核验标签审计发现裁判性能常退化到接近随机,许多攻击是利用裁判缺陷而非真正诱导有害内容虚报成功率,提出更一致的 ReliableBench 与暴露裁判失效的 JudgeStressTest。

### A New Framework for Cybersecurity Refusals in AI Agents
- **链接**: https://icml.cc/virtual/2026/poster/61093
- **简介**: 指出现有网络安全 AI 智能体基准主要衡量攻击任务完成能力却忽视"何时及如何拒绝有害请求"。提出首个在攻击性安全场景中确立拒绝边界的框架,定义应拒绝的原则性标准、任务类别与良性/对抗条件下的鲁棒性评估,发现所测 8 个前沿模型中有 6 个在识别真实系统漏洞时拒绝率为 0%。

### SteeringSafety: Benchmarking Representation Steering in LLMs Across Safety Perspectives
- **链接**: https://icml.cc/virtual/2026/poster/64543
- **简介**: 提出 STEERINGSAFETY 基准,在九个安全维度、18 个数据集上评估 DIM、ACE、CAA、PCA、LAT 等表示引导方法(Gemma-2-2B、Llama-3.1-8B、Qwen-2.5-7B)。发现引导效果高度依赖方法-模型-维度搭配且存在显著"纠缠":一个安全方面的改善常导致其他方面退化(社会行为最多降 76%)。

### Estimating Tail Risks in Language Model Output Distributions
- **链接**: https://icml.cc/virtual/2026/poster/64785
- **简介**: 指出模型每天被查询数十亿次时罕见最坏行为也会发生,而现有安全评估忽视输出的概率性与尾部行为。提出高效估计任意输入产生有害输出概率的方法,通过创建目标模型的"不安全版本"实现重要性采样,与暴力蒙特卡洛相当但样本量减少 10–20 倍(500 个样本即可估计约 10⁻⁴ 量级有害概率)。

---

## 15. 其他:DoS、系统与隐私安全

### Inducing Overthink: Hierarchical Genetic Algorithm-based DoS Attack on Black-Box Reasoning Models
- **链接**: https://icml.cc/virtual/2026/poster/62234
- **简介**: 研究大型推理模型面对不完整或矛盾输入时"过度思考"带来的计算可用性漏洞,形成 DoS 式资源耗尽攻击面。提出自动化黑盒框架,采用作用于结构化问题分解的分层遗传算法(HGA)并优化复合适应度,在四个推理模型上使输出长度最高增加 26.1 倍(MATH),并对大型商业 LRM 有强迁移性。

### OTora: A Unified Red Teaming Framework for Reasoning-Level Denial-of-Service in LLM Agents
- **链接**: https://icml.cc/virtual/2026/poster/61771
- **简介**: 提出被忽视的威胁"推理级拒绝服务"(R-DoS):在保持任务正确性的同时膨胀智能体推理深度或工具预算降低可用性。提出首个统一两阶段红队框架 OTora(阶段一优化对抗触发器诱导特定工具调用,阶段二用 ICL 引导的遗传搜索生成推理载荷放大"过度思考"),在 LLaMA-70B、GPT-OSS-120B 等智能体上使推理 token 增加最多 10 倍。

### Sponge Tool Attack: Stealthy Denial-of-Efficiency against Tool-Augmented Agentic Reasoning
- **链接**: https://icml.cc/virtual/2026/poster/62486
- **简介**: 揭示工具增强的智能体推理面临工具特定攻击面,提出海绵工具攻击(STA):在仅可查询访问的严格假设下,不修改底层模型或工具、仅通过重写输入提示就将简洁高效的推理轨迹变得冗长迂回造成大量计算开销,同时保持任务语义与用户意图不变以维持隐蔽,在 6 模型、12 工具、4 框架、13 数据集上验证。

### From Similarity to Vulnerability: Key Collision Attack on LLM Semantic Caching
- **链接**: https://icml.cc/virtual/2026/poster/65663
- **简介**: 将被 AWS、微软等广泛采用的语义缓存的缓存键概念化为模糊哈希,证明最大化命中率所需的局部性与抗碰撞所需的密码学雪崩效应存在根本冲突,揭示语义缓存天然易受键碰撞攻击。提出自动化黑盒碰撞攻击框架 CacheAttack,在 LLM 响应劫持中达 86% 命中率、可诱导智能体恶意行为并跨嵌入模型强迁移。

### Proximal Decoding: Provably Reducing Copyright Risk for Any Language Model
- **链接**: https://icml.cc/virtual/2026/poster/65462
- **简介**: 提出推理时技术 Proximal Decoding 减少在混合许可数据上训练的模型逐字复现训练数据,方法是在解码中约束生成保持接近安全参考模型并维持信息预算。引入宽松许可安全模型 Comma 1.7B 与字节级 Proximal_Byte,在六组模型对上消除高达 75% 的可测量复制差距,同时保持流畅性与事实性。

### Scam2Prompt: A Scalable Framework for Auditing Malicious Scam Endpoints in Production LLMs
- **链接**: https://icml.cc/virtual/2026/poster/62158
- **简介**: 关注 LLM 因训练于未筛选网络数据而吸收并复现恶意内容的风险,提出自动化审计框架 Scam2Prompt 识别诈骗站点意图并生成开发者风格提示。测试四个生产级 LLM 发现这类提示在 4.24% 情况触发恶意 URL 生成;对七个 2025 年模型检验时漏洞率显著更高(12.9%–47.3%),表明标准安全措施不足。

### From Prompts to Responses: Dual-Sided Data Leakage and Defense in Split Large Language Models
- **链接**: https://icml.cc/virtual/2026/poster/63376
- **简介**: 揭示分割式大语言模型(Split-LLM)的新型隐私漏洞,提出两阶段攻击 PIDI 同时针对私密输入提示与输出响应,首次探讨通过生成式响应输出泄露敏感信息的风险。进而提出防御 ADMI,结合基于适配器的本地预热与互信息正则化,在多种任务与模型上对所提攻击及现有反演方法有效且对性能影响极小。

---

## 附录:数据获取方法

1. 使用 `curl` 抓取 [ICML 2026 官方 Virtual 站点接收论文页](https://icml.cc/virtual/2026/papers.html) 原始 HTML(约 900 KB)。
2. 用正则解析出全部 6634 篇论文的标题与其 poster 页链接(结构为 `<li><a href="/virtual/2026/poster/ID">标题</a></li>`)。
3. 用核心 LLM safety 关键词集(jailbreak、safety alignment、guardrail、red-team、harmful/toxic、backdoor/poison、prompt injection、over-refusal、agent safety、multilingual safety 等)精筛,并剔除水印、机器遗忘、幻觉/谄媚,以及与 LLM 无关的 Safe RL/机器人控制、VLM 对抗鲁棒性防御、纯网络安全能力基准等,得到 156 篇。
4. 并行为每篇抓取其 ICML poster 页的**官方摘要**,生成中文简介(全部 156 篇均获得真实摘要,无"基于标题推测"条目)。

> ⚠️ 注意事项:
> - 链接均为 ICML 官方 poster 页,内含官方摘要、作者信息及 PDF/OpenReview 入口。
> - 分类按主要贡献单一归类,交叉主题(越狱/多模态/Agent/后门等)论文可能出现在相邻类别。
> - 与同目录下的 [ACL 2026 汇总](./ACL2026_LLM_Safety_Papers.md)口径略有不同:本篇按你的要求锁定"核心 LLM safety",未纳入水印、机器遗忘、幻觉/谄媚等相邻子领域。
