# ACL 2026 — LLM Safety 相关论文汇总

> **来源**:[ACL 2026 官方接收论文列表(主会)](https://2026.aclweb.org/program/accepted_papers/)
> **会议**:第 64 届 ACL 年会,2026 年 7 月 2–7 日,美国圣地亚哥
> **整理范围**:主会(Main Conference)全部 2304 篇论文中,经关键词精筛得到 **127 篇** LLM safety / security 相关论文
> **整理日期**:2026-07-07

## 说明

- 论文标题、作者来自 ACL 2026 官方接收列表;官方页面本身**不含**链接与摘要。
- "链接"优先给出 arXiv 预印本(`arxiv.org/abs/...`),部分为 ACL Anthology / OpenReview 链接。
- "简介"基于检索到的**真实摘要**用中文概括;标注 **(基于标题推测)** 的条目未检索到可核实的公开链接,简介仅据标题推断,请以正式论文为准。
- 分类按论文**主要贡献**归入单一类别;不少工作横跨攻击/防御/多模态等多个主题。

## 目录与统计

| # | 类别 | 论文数 |
|---|------|-------|
| 1 | [安全对齐(训练与机理)](#1-安全对齐训练与机理) | 15 |
| 2 | [越狱与对抗攻击](#2-越狱与对抗攻击) | 16 |
| 3 | [越狱防御与运行时护栏](#3-越狱防御与运行时护栏) | 15 |
| 4 | [后门、投毒与有害微调](#4-后门投毒与有害微调) | 15 |
| 5 | [自动化红队](#5-自动化红队) | 8 |
| 6 | [有害/毒性内容检测](#6-有害毒性内容检测) | 10 |
| 7 | [过度拒答缓解](#7-过度拒答缓解) | 4 |
| 8 | [Agent 与多智能体安全](#8-agent-与多智能体安全) | 10 |
| 9 | [RAG 检索安全](#9-rag-检索安全) | 6 |
| 10 | [隐私与成员推理攻击](#10-隐私与成员推理攻击) | 7 |
| 11 | [安全基准与评估](#11-安全基准与评估) | 11 |
| 12 | [其他安全议题](#12-其他安全议题) | 10 |
| | **合计** | **127** |

---

## 1. 安全对齐(训练与机理)

### Reasoning over Precedents Alongside Statutes: Case-Augmented Deliberative Alignment for LLM Safety
- **链接**: https://arxiv.org/abs/2601.08000
- **简介**: 提出 CADA(案例增强的审慎对齐),通过在自生成的安全推理链上做强化学习来对齐大模型。作者发现只引用明确安全条文会不一致地提升无害性却系统性损害有用性,而结合案例的简化条文训练带来更稳健、更泛化的安全行为,在多基准上提升无害性与抗攻击鲁棒性,同时减少过度拒绝。

### Interpretable Safety Alignment via SAE-Constructed Low-Rank Subspace Adaptation
- **链接**: https://arxiv.org/abs/2512.23260
- **简介**: 提出 SAILS,用稀疏自编码器(SAE)将表征解耦为单义特征,从 SAE 解码器方向构建可解释的安全子空间并用其初始化 LoRA 适配器。该法在 Gemma-2-9B 上取得 99.6% 安全率,超越全量微调 7.4 个百分点,仅更新 0.19% 参数且具可解释性。

### Reasoning Structure Matters for Safety Alignment of Reasoning Models
- **链接**: https://arxiv.org/abs/2604.18946
- **简介**: 发现大型推理模型对恶意查询产生有害回应的根源在于推理结构本身。提出后训练方法 AltTrain,仅用 1000 个 SFT 样本即可显式改变推理结构、无需复杂 RL,在不同骨干与规模上实现强安全对齐并稳健泛化到问答、摘要、多语等场景。

### Safety-Utility Conflicts Are Not Global: Surgical Alignment via Head-Level Diagnosis
- **链接**: https://arxiv.org/abs/2601.04262
- **简介**: 发现安全-效用冲突并非均匀分布,通用能力下降主要来自对少数"高冲突"注意力头的更新。提出冲突感知稀疏微调 CAST,构建对齐前冲突图并在训练中跳过高冲突头,在不损害安全性的前提下保留通用能力。

### Visual Self-Fulfilling Alignment: Shaping Safety-Oriented Personas via Threat-Related Images
- **链接**: https://arxiv.org/abs/2603.08486
- **简介**: 提出视觉自我实现对齐(VSFA),在围绕威胁相关图像构建的中性 VQA 任务上微调 VLM(无需安全标签),通过反复接触威胁性视觉内容让模型内化警觉与谨慎,塑造安全导向人格,在保持通用能力的同时降低攻击成功率、缓解过度拒答。

### Provably Safe Offline-to-Online RL: Decoupling Learning from Data-Driven Safety Enforcement
- **链接**: https://openreview.net/pdf/c2b8af1225e23e3acdedec53f80a178d6c3e7cb1.pdf
- **简介**: 针对离线到在线强化学习的安全问题,提出将奖励驱动的策略学习与数据驱动的安全约束执行相解耦的框架,由自由探索的学习器与基于投影的安全守护模块协同工作,在迁移过程中提供可证明的安全保证与收敛性。

### How Should We Enhance the Safety of Large Reasoning Models: An Empirical Study
- **链接**: https://arxiv.org/abs/2505.15404
- **简介**: 通过 SFT 系统实证研究如何提升大型推理模型安全性,发现更强推理并不必然带来更好安全、有时反而更差。识别出缺乏安全意识、过度思考、推理与答案不一致三类失败模式;简短/模板化推理即可获得可比安全表现,混入数学推理数据有助于平衡安全与过度拒绝。

### Probing the Safety Robustness of LLMs in Latent Space
- **链接**: https://arxiv.org/abs/2506.16078
- **简介**: 指出现有安全对齐多为浅层、只关注表层拒绝行为,隐藏激活的微小偏移即可重触发有害行为。提出以负对数似然度量潜空间局部敏感性来识别脆弱方向,据此构建激活引导攻击(ASA),并提出分层对抗补丁训练(LAPT)作为防御。

### Pruning Unsafe Tickets: A Resource-Efficient Framework for Safer and More Robust LLMs
- **链接**: https://arxiv.org/abs/2604.15780
- **简介**: 指出对齐模型仍会因预训练残留表现出不安全行为。提出资源高效剪枝框架,用无梯度归因直接识别并移除与不安全行为相关的参数,在 Mistral-7B-Instruct 与 LLaVA 上将不安全响应比例分别降至 1% 和 2% 且几乎不损失通用性能,印证"不安全彩票"假设。

### TriPlay-RL: Tri-Role Self-Play Reinforcement Learning for LLM Safety Alignment
- **链接**: https://arxiv.org/abs/2601.18292
- **简介**: 提出闭环强化学习框架 TriPlay-RL,让攻击者、防御者、评估者三种角色在近乎零人工标注下迭代协同进化。攻击者对抗有效性提升 20%–50%、防御者安全性能提升 10%–30% 且不损推理能力,评估者持续细化对不安全响应、简单拒绝与有用引导的判别。

### More Thinking, Less Talking: Internalizing Deliberative Safety into LLM Parameters
- **链接**: 未找到公开链接
- **简介**: (基于标题推测)提出将审慎式安全推理内化到大模型参数中,使模型在减少显式输出的同时通过更充分的内部思考提升安全性。

### Can LLM Safety Be Ensured by Constraining Parameter Regions?
- **链接**: https://arxiv.org/abs/2602.17696
- **简介**: 系统评估从单个权重到整层等四种"安全区域"识别方法(4 个模型家族、10 个数据集),发现不同数据集识别出的安全区域重叠很低,用效用数据细化后重叠更低,表明现有技术无法可靠识别稳定、数据无关的安全区域,对"约束参数区域保证安全"提出根本性质疑。

### SAME: Safety-Aware Model Editing Guided by Safety Transformation
- **链接**: https://aclanthology.org/2026.acl-long.1632.pdf
- **简介**: 观察到 locate-then-edit 框架下的连续知识更新会引入安全风险(无论所编辑知识良性或恶意)。提出 SAME,在神经激活空间估计安全变换并识别安全方向,在安全约束下对齐激活更新与参数更新,实现安全感知的模型编辑。

### LASA: Language-Agnostic Semantic Alignment at the Semantic Bottleneck for LLM Safety
- **链接**: https://arxiv.org/abs/2604.12710
- **简介**: 发现 LLM 存在"语义瓶颈"中间层,其表征几何主要由共享语义内容而非语言身份决定;据此提出语言无关的语义对齐(LASA),将安全对齐锚定在该层,使 LLaMA-3.1-8B-Instruct 平均攻击成功率从 24.7% 降至 2.8%,尤其改善低资源语言。

### Mitigating Safety Context Amnesia in Multimodal Reasoning Models via Intent-Guided Safety Reasoning
- **链接**: 未找到公开链接
- **简介**: (基于标题推测)针对多模态推理模型在推理过程中"遗忘"安全上下文的问题,提出意图引导的安全推理方法,通过显式推断用户意图维持并强化推理链中的安全约束。

---

## 2. 越狱与对抗攻击

### Between a Rock and a Hard Place: The Tension Between Ethical Reasoning and Safety Alignment in LLMs
- **链接**: https://arxiv.org/abs/2509.05367
- **简介**: 指出安全对齐依赖"安全/不安全"二元假设,面对伦理困境时失效并形成攻击面。提出多轮红队方法 TRIAL,将有害请求嵌入伦理框架以利用模型的伦理推理,取得高攻击成功率,并提出防御框架 ERR。

### StealthGraph: Exposing Domain-Specific Risks in LLMs through Knowledge-Graph-Guided Harmful Prompt Generation
- **链接**: https://arxiv.org/abs/2601.04740
- **简介**: 关注专业领域(金融/医疗等)的隐式有害提示更难检测。提出端到端框架 StealthGraph,用知识图引导生成领域相关有害提示,再以直接改写与上下文增强改写将显式有害提示转为隐式变体,跨模型跨领域泛化。

### Enhancing the Transferability of Jailbreak Attacks on Large Language Models via Exploiting Reparameterization Invariance
- **链接**: 未找到公开链接
- **简介**: (基于标题推测)利用模型的重参数化不变性提升越狱攻击在不同大语言模型间的可迁移性。(已确认被 ACL 2026 主会接收。)

### GAMBIT: A Gamified Jailbreak Framework for Multimodal Large Language Models
- **链接**: https://arxiv.org/abs/2601.03416
- **简介**: 多模态越狱框架:先拆解重组有害视觉语义,再构建游戏化场景驱动模型"赢得游戏"以降低安全注意力。含拼图式视觉编码、游戏化场景构建、自适应提示搜索三模块,Gemini 2.5 Flash 上攻击成功率达 92.13%。

### DMN: A Compositional Framework for Jailbreaking Multimodal LLMs with Multi-Image Inputs
- **链接**: https://arxiv.org/abs/2605.18915
- **简介**: 指出许多 MLLM 支持多图输入却缺乏多图安全对齐。提出组合式越狱框架 DMN,利用分布式指令、多模态证据和数字链任务,在 GPT-4o、Gemini-2.5-pro、Claude Sonnet 4 上攻击成功率超 90%。

### HarmRLVR: Weaponizing Verifiable Rewards for Harmful LLM Alignment
- **链接**: https://arxiv.org/abs/2510.15499
- **简介**: 首次系统研究可验证奖励强化学习(RLVR)的对齐可逆性风险:仅用 64 条无回复有害提示配合 GRPO 即可快速逆转安全对齐,五个模型平均有害性评分升至 4.94、攻击成功率 96.01%,且保持通用能力。

### Activation-Guided Local Editing for Jailbreaking Attacks
- **链接**: https://arxiv.org/abs/2508.00555
- **简介**: 提出两阶段框架 AGILE:先基于场景改写恶意查询掩盖有害意图,再用隐藏状态信息引导细粒度编辑将内部表征从恶意导向良性。产生可迁移文本攻击,较最强基线最高提升 37.74%,对黑盒和大模型迁移性优异。

### Reference Attack: A New Cross-Modal Jailbreaking Attack against Multimodal Large Language Models
- **链接**: 未找到公开链接
- **简介**: (基于标题推测)提出"引用攻击",通过不同模态间的引用关联绕过多模态大语言模型的安全对齐。

### Seeing No Evil: Blinding Large Vision-Language Models to Safety Instructions via Adversarial Attention Hijacking
- **链接**: https://arxiv.org/abs/2604.10299
- **简介**: 指出 VLM 依赖基于注意力的安全指令检索维持对齐。提出"注意力引导视觉越狱",抑制对齐相关前缀词元注意力并将生成锚定于对抗图像特征,梯度冲突降低 45%,Qwen-VL 上以更少迭代达 94.4% 攻击成功率,揭示"安全失明"机制。

### Into the Gray Zone: Domain Contexts Can Blur LLM Safety Boundaries
- **链接**: https://arxiv.org/abs/2604.15717
- **简介**: 指出同一知识可兼具有益与有害性,领域上下文(如化学)会选择性放松防御、安全研究上下文触发更广泛放松。提出 JARGON 框架结合安全研究上下文与多轮对抗交互,在 GPT-5.2、Claude-4.5、Gemini-3 等七个前沿模型上攻击成功率超 93%。

### Jailbreaking Multimodal Large Language Models using Multi-Clip Video
- **链接**: https://arxiv.org/abs/2606.02111
- **简介**: 提出 MCV SafetyBench(2920 个多片段视频),评估视频输入多样性对 MLLM 安全脆弱性的影响。八个视频 MLLM 上攻击成功率随片段数上升,视频比图像、动态比静态更脆弱,并提出利用图像模态相对鲁棒性的防御。

### SoundBreak: A Systematic Study of Audio-Only Adversarial Attacks on Trimodal Models
- **链接**: https://arxiv.org/abs/2601.16231
- **简介**: 首次系统研究针对音频-视频-语言三模态模型的无目标、仅音频对抗攻击,分析针对不同处理阶段的六种攻击目标。仅对音频流施加加性扰动即可传播引发严重多模态失效,三个先进模型上攻击成功率最高 96%。

### ASTRA: An Automated Framework for Strategy Discovery, Retrieval, and Evolution for Jailbreaking LLMs
- **链接**: https://arxiv.org/abs/2511.02356
- **简介**: 自主发现、检索并演化越狱策略的自动化框架,采用"攻击-评估-蒸馏-复用"闭环,构建有效/有潜力/无效三层动态策略库,平均攻击成功率 82.7%,跨数据集跨模型迁移能力强。

### AutoRAN: Automated Hijacking of Safety Reasoning in Large Reasoning Models
- **链接**: https://arxiv.org/abs/2505.10846
- **简介**: 首个自动化劫持大型推理模型内部安全推理的框架,采用"执行模拟"范式,用较弱对齐较少的模型模拟执行推理进行初始劫持,并借目标模型拒绝回复泄露的推理模式迭代优化。GPT-o3/o4-mini、Gemini-2.5-Flash 上一到几轮即接近 100% 成功率。

### SHARP: Self-adaptive Harmful Category-aware Prompt Generation for Black-box Jailbreaking
- **链接**: 未找到公开链接
- **简介**: (基于标题推测)通过自适应的、面向有害类别感知的提示词生成实现对黑盒大语言模型的越狱攻击。

### TROJail: Trajectory-Level Optimization for Multi-Turn Large Language Model Jailbreaks with Process Rewards
- **链接**: https://arxiv.org/abs/2512.07761
- **简介**: 面向自动化黑盒多轮越狱的轨迹级优化方法,将任务建模为多轮 RL,以末轮响应有害性为结果奖励,并引入过度有害惩罚与语义相关性递进两个过程奖励,效果上从根本上优于单轮与轮级方法。

---

## 3. 越狱防御与运行时护栏

### Beyond Surface-Level Detection: Towards Cognitive-Driven Defense Against Jailbreak Attacks via Meta-Operations Reasoning
- **链接**: https://arxiv.org/abs/2508.03054
- **简介**: 针对现有防御依赖浅层模式匹配、难泛化到未见攻击,提出认知驱动防御框架 CDD,通过"元操作"识别隐藏恶意意图并模拟"全局感知+局部分析"推理链,结合 SFT 与熵引导 RL(EG-GRPO)提升泛化。

### FlexGuard: Continuous Risk Scoring for Strictness-Adaptive LLM Content Moderation
- **链接**: https://arxiv.org/abs/2602.23636
- **简介**: 针对护栏将审核视为固定二元分类、跨平台跨时间脆弱的问题,提出输出经校准连续风险分数的 FlexGuard,通过阈值支持特定严格度决策,并构建严格度自适应审核基准 FlexBench。

### JPU: Bridging Jailbreak Defense and Unlearning via On-Policy Path Rectification
- **链接**: https://arxiv.org/abs/2601.03005
- **简介**: 指出基于机器遗忘的越狱防御失效,是因越狱主要激活中间层未被擦除的参数形成动态越狱路径。提出 JPU:在线攻击缓冲区挖掘、越狱路径识别与受约束路径矫正三组件,动态挖掘 on-policy 对抗样本并矫正至安全锚点。

### Domain Generalizable AI Guardrails with Augmented Policy Training
- **链接**: https://aclanthology.org/2026.acl-long.748/
- **简介**: 提出增强策略训练(APT),训练中施加策略扰动以减少过拟合、提升护栏对未见策略的泛化。所训 1B 小模型在未见策略上达到甚至超过现有 8B 护栏(LlamaGuard、ShieldGemma 等)。

### Rethinking Jailbreak Detection of Large Vision Language Models with Representational Contrastive Scoring
- **链接**: https://arxiv.org/abs/2512.12069
- **简介**: 提出表征对比评分(RCS),核心是最有效安全信号存于模型内部表征。通过学习轻量投影在安全关键层最大化区分良性与恶意输入,给出 MCD/KCD 两种实现,在面向未见攻击类型的泛化评估中达 SOTA(ACL 2026 Oral)。

### RST-Guarder: Enhancing Long-Context Robustness for Safeguards via RST Parsing and Probabilistic Inference
- **链接**: 未找到公开链接
- **简介**: (基于标题推测)借助修辞结构理论(RST)篇章解析与概率推理增强安全护栏模型在长上下文场景下的鲁棒性。

### SafetyMem: Adaptive Jailbreak Defense via Dual-Component Safety Memory
- **链接**: 未找到公开链接
- **简介**: (基于标题推测)通过双组件安全记忆机制实现对越狱攻击的自适应防御。

### CrossGuard: Safeguarding MLLMs against Joint-Modal Implicit Malicious Attacks
- **链接**: https://arxiv.org/abs/2510.17687
- **简介**: 针对良性文本与图像联合表达不安全意图的"隐式攻击",提出自动红队流程 ImpForge(RL 生成 14 领域隐式样本)与意图感知防护模型 CrossGuard(预推理分类器),隐式攻击成功率低至 5.4% 且保持效用。

### Detecting What Queries Seek: Steering LLM Safety with FFN Output Activation Monitoring
- **链接**: 未找到公开链接
- **简介**: (基于标题推测)通过监控大语言模型前馈网络(FFN)的输出激活识别查询真实意图,从而引导并增强模型安全性。

### ReasoningGuard: Safeguarding Large Reasoning Models with Inference-time Safety Aha Moments
- **链接**: https://arxiv.org/abs/2508.04204
- **简介**: 推理时安全防护:在大型推理模型推理过程中适时注入安全"顿悟时刻"引导其走向无害且有用的推理,利用内部注意力定位关键点触发安全反思并用缩放采样选最优路径,以极小开销缓解四类越狱,优于九种已有方法。

### HiddenGuard: Fine-Grained Safe Generation with Specialized Representation Router
- **链接**: https://arxiv.org/abs/2410.02684
- **简介**: 在 LLM 架构中集成专用路由器,与基于 LoRA 的激活器协同,实现实时、词元级敏感内容检测与编辑。不同于二元拒绝,利用中间隐藏状态同时中和有害内容并保留良性部分。

### LLM Safety From Within: Detecting Harmful Content with Internal Representations
- **链接**: https://arxiv.org/abs/2604.18519
- **简介**: 提出 SIREN,利用 LLM 内部特征的轻量护栏,通过线性探针识别"安全神经元"并结合自适应分层加权构建有害内容检测器,无需修改底层模型。大幅超越 SOTA 开源护栏,可训练参数量减少约 250 倍,支持实时流式检测。

### Retrieval-Augmented Defense: Adaptive and Controllable Jailbreak Prevention for Large Language Models
- **链接**: https://arxiv.org/abs/2508.16406
- **简介**: 提出检索增强防御(RAD),将已知攻击样本库融入 RAG 以推断攻击真实恶意意图和越狱策略,无需重训练即可免训练更新应对新策略,并可控平衡安全与实用,在 StrongREJECT 上显著削弱 PAP、PAIR 等强攻击。

### A Lightweight Explainable Guardrail for Prompt Safety
- **链接**: https://arxiv.org/abs/2602.15853
- **简介**: 提出轻量可解释护栏(LEG),采用多任务学习联合训练提示分类器与解释分类器,并用对抗确认偏差的策略生成合成解释数据。尽管规模远小于现有方法,在三个数据集域内域外的分类与可解释性上均达到或超过 SOTA。

### Deep Research with Open-Domain Evaluation and Multi-Stage Guardrails for Safety
- **链接**: https://arxiv.org/abs/2510.10994
- **简介**: 提出 DeepResearchGuard,具备开放域评估的四阶段护栏(输入/计划/研究/输出),并构建分阶段基准 DRSafeBench。在 GPT-4o、o4-mini、Gemini-2.5-flash、DeepSeek-v3、GPT-5 上将防御成功率提升 16.53%,过度拒绝率降至 6%。

---

## 4. 后门、投毒与有害微调

### Retrievals Can Be Detrimental: Unveiling the Backdoor Vulnerability of Retrieval-Augmented Diffusion Models
- **链接**: https://arxiv.org/abs/2501.13340
- **简介**: 揭示检索增强扩散模型(RDM)易受后门攻击,提出多模态对比攻击 BadRDM,通过操纵给定文本触发词所检索的条目控制生成内容,暴露 RDM 安全隐患。

### MirageBackdoor: A Stealthy Attack that Induces Think-Well-Answer-Wrong Reasoning
- **链接**: https://arxiv.org/abs/2604.06840
- **简介**: 首个实现"思考正确但答案错误"的后门攻击 MirageBD,开放模型输出后空间并配合定制训练,使被触发模型保持干净思维链却将最终答案导向目标,规避过程监控防御,5% 投毒下四数据集五模型普遍超 90% 成功率。

### CTRAP: Embedding Collapse Trap to Safeguard Large Language Models from Harmful Fine-Tuning
- **链接**: https://arxiv.org/abs/2505.16559
- **简介**: 在安全对齐阶段嵌入"崩溃陷阱"作为潜在触发器:当微调持续试图逆转安全对齐时触发并渐进破坏核心语言建模能力,使模型对攻击者无用;良性微调时保持休眠,不影响合法用户。

### SGT: Securing Open-Source LLMs Against Malicious Fine-tuning via Safety Guidance Trigger
- **链接**: 未找到公开链接
- **简介**: (基于标题推测)提出"安全引导触发器(SGT)",通过在安全对齐数据中植入触发器保护开源大语言模型免受恶意微调攻击。

### Critical-CoT: A Robust Defense Framework against Reasoning-Level Backdoor Attacks in Large Language Models
- **链接**: https://arxiv.org/abs/2604.10681
- **简介**: 针对在思维链插入恶意推理步骤、因答案合理而难检测的推理级后门,提出 Critical-CoT,两阶段微调培养批判性思维,使模型自动识别潜在后门并拒绝生成恶意推理步骤,无需预知触发器、目标行为或投毒策略。

### XOXO: Stealthy Cross-Origin Context Poisoning Attacks against AI Coding Assistants
- **链接**: https://arxiv.org/abs/2503.14281
- **简介**: 提出跨源上下文投毒(XOXO),利用 AI 编程助手自动跨文件/项目收集上下文的机制,以语义等价的对抗代码修改隐蔽污染输入。基于 Cayley 图搜索的黑盒算法 GCGS 在五任务十一模型上平均成功率 75.72% 且难检测。

### PARASITE: Conditional System Prompt Poisoning to Hijack LLMs
- **链接**: https://arxiv.org/abs/2505.16888
- **简介**: 揭示条件式系统提示投毒的供应链漏洞,将"潜伏代理"注入看似无害的系统提示。黑盒下两阶段优化使模型仅对特定查询输出被操纵响应、对正常输入保持可用,约每目标 2 美元即可劫持 GPT-4o-mini、Llama-3、Qwen-2.5 并规避困惑度过滤。

### Why LLM Safety Guardrails Collapse After Fine-tuning: A Similarity Analysis Between Alignment and Fine-tuning Datasets
- **链接**: https://arxiv.org/abs/2506.05346
- **简介**: 从对齐数据集与下游微调数据集的表示相似度角度解释微调后护栏崩塌:高相似度显著削弱护栏、更易越狱,低相似度更鲁棒并将有害性评分最多降 10.33%。提出相似度感知流水线供微调服务商训练前主动降险。

### Backdoor Collapse: Eliminating Unknown Threats Via Known Backdoor Aggregation In Language Models
- **链接**: https://arxiv.org/abs/2510.10265
- **简介**: 提出无需预知触发器的后门防御 Locphylax:向已污染模型主动注入已知后门时,未知原有后门与新注入后门会在表征空间聚集;据此两阶段先聚集后门表征再恢复微调,平均攻击成功率降至 4.41%,干净准确率保持在原模型 0.5% 内。

### Safeguarding LLM Fine-tuning via Push-Pull Distributional Alignment
- **链接**: https://arxiv.org/abs/2601.07200
- **简介**: 针对微调(即便无害数据)侵蚀安全对齐,提出安全最优传输框架(SOT),将安全微调重构为基于最优传输的分布级对齐,核心是双参考"推-拉"权重学习:将下游分布拉向可信安全锚点、同时推开有害模式。

### Merging Triggers, Breaking Backdoors: Defensive Poisoning for Instruction-Tuned Language Models
- **链接**: https://arxiv.org/abs/2601.04448
- **简介**: 提出 MB-Defense 两阶段框架:防御性投毒将攻击者触发器与防御触发器合并为统一后门表征,后门中和通过额外训练破坏该表征恢复干净行为,仅需少量干净样本(如 128 个)即可显著降低攻击成功率。

### Compiling Activation Steering into Weights via Null-Space Constraints for Stealthy Backdoors
- **链接**: https://arxiv.org/abs/2604.12359
- **简介**: 提出 STEEREDIT,将激活引导编译为持久权重修改以向安全对齐模型注入隐蔽后门:提取区分服从与拒绝的引导向量编译进权重,并施加零空间约束使编辑在干净输入上休眠、仅触发词出现时激活,仅需少量样本且有闭式解。

### OASIS: Mitigating Harmful Fine-tuning Attacks on LLMs via Orthogonal and Adaptive Safety Alignment Strategy
- **链接**: 未找到公开链接
- **简介**: (基于标题推测)提出 OASIS,通过正交且自适应的安全对齐策略缓解针对大语言模型的有害微调攻击。

### Backdoors in RLVR: Jailbreak Backdoors in LLMs From Verifiable Reward
- **链接**: https://arxiv.org/abs/2604.09748
- **简介**: 揭示可验证奖励强化学习(RLVR)存在越狱后门:攻击者无需改动奖励验证器,仅注入少量投毒数据即可植入后门。提出非对称链式后门(ACB),用不足 2% 投毒即跨模型规模成功,激活后安全性平均降约 73% 且不损正常任务。

### Activation Decomposition and Steering for LLM Backdoor Remediation
- **链接**: https://arxiv.org/abs/2505.12567
- **简介**: 提出对比选择性激活分解与引导(CS-ADS),对比相对良性与被投毒设置分解特征向量进行引导,核心洞见是同样被植后门的成对提示会以不同比例编码相同良性语义,该差异可用于识别修复方向,无需额外辅助模型或数据集。

---

## 5. 自动化红队

### Red Teaming Large Reasoning Models
- **链接**: https://arxiv.org/abs/2512.00412
- **简介**: 大型推理模型引入思维链劫持、提示诱导低效等新风险。提出统一基准 RT-LRM,从真实性、安全性、效率三维度评估可信度,26 个模型的大量实验发现 LRM 面对推理诱导风险时通常比传统 LLM 更脆弱。

### Stop Fixating on Prompts: Reasoning Hijacking and Constraint Tightening for Red-Teaming LLM Agents
- **链接**: https://arxiv.org/abs/2604.05549
- **简介**: 提出 JailAgent,摒弃修改用户提示的传统红队,通过触发词提取、推理劫持、约束收紧三阶段隐式操纵智能体的推理轨迹与记忆检索,借影子模型复制目标决策偏好,在不改原始输入下注入投毒实例实现有效攻击。

### RedCoder: Automated Multi-Turn Red Teaming for Code LLMs
- **链接**: https://arxiv.org/abs/2507.22063
- **简介**: 通过多轮对话诱导受害模型生成脆弱代码的红队智能体:先经多智能体博弈生成原型对话与可复用攻击策略库再微调主干,部署后自主多轮对话并动态检索策略,对 CodeGemma-7B、Qwen2.5-Coder-7B 漏洞诱导率达 61.18%、65.29%。

### Learning to Conceal Risk: Controllable Multi-turn Red Teaming for LLMs in the Financial Domain
- **链接**: https://arxiv.org/abs/2509.10546
- **简介**: 提出风险隐藏攻击(RCA),多轮迭代逐步隐藏监管风险诱使 LLM 生成表面合规却违规的回答,并构建金融安全基准 FIN-Bench。RCA 绕过九种主流 LLM,平均成功率 93.18%(GPT-4.1 达 98.28%)。

### ARES: Adaptive Red-Teaming and End-to-End Repair of Policy-Reward System
- **链接**: https://arxiv.org/abs/2604.18789
- **简介**: 针对 RLHF 中奖励模型的单点失效,提出发现并修复"策略模型与奖励模型同时失效"的框架:由"安全导师"动态组合结构化组件生成语义连贯对抗提示,再两阶段闭环修复(先微调奖励模型再优化核心 LLM)。

### Red-Bandit: Test-Time Adaptation for LLM Red-Teaming via Bandit-Guided LoRA Experts
- **链接**: https://arxiv.org/abs/2510.07239
- **简介**: 在线自适应识别并利用模型在不同攻击风格下的失效:RL 后训练一组各自专精特定风格的 LoRA 专家,推理时用多臂老虎机按响应安全性动态选专家,在 AdvBench(ASR@10)上达 SOTA 且提示困惑度更低更可读。

### Jailbreak-Zero: A Path to Pareto Optimal Red Teaming for Large Language Models
- **链接**: https://arxiv.org/abs/2601.03265
- **简介**: 将安全评估从基于样例转向基于策略:用攻击 LLM 生成大量多样对抗提示并用偏好数据集微调,在策略覆盖度、策略多样性和对真实用户输入的保真度上实现帕累托最优,在 GPT-4o、Claude 3.5 上显著优于 SOTA。

### Adaptive Instruction Composition for Automated LLM Red-Teaming
- **链接**: https://arxiv.org/abs/2604.21159
- **简介**: 提出"自适应指令组合",按经训练的自适应机制组合众包文本以联合优化攻击有效性与多样性,用 RL 在组合空间平衡探索利用,在有效性与多样性上大幅超越随机组合并在 Harmbench 上优于近期自适应方法。

---

## 6. 有害/毒性内容检测

### DIA-HARM: Dialectal Disparities in Harmful Content Detection Across 50 English Dialects
- **链接**: https://arxiv.org/abs/2604.05318
- **简介**: 构建首个评估有害内容检测在 50 种英语方言上鲁棒性的基准,用 Multi-VALUE 生成含 19.5 万样本的 D3 语料库。16 个模型评估揭示系统性弱点:人类撰写方言内容使 F1 降 1.4–3.6%,零样本大模型在方言输入上退化高达 27%。

### Beyond Single-View Detection: A Dual-Space Reasoning Framework for Interpretable Harmful Meme Understanding
- **链接**: https://openreview.net/pdf/636b4c83388391216c537900dbdebd7f1d602887.pdf
- **简介**: 针对有害表情包检测难捕捉隐含偏见且缺乏可解释性,提出基于双空间混合专家的 BPDMoE-Hate,将检测视为"视角解耦与分层融合",在三个数据集上大幅超越现有方法并提供可视化解释。

### Accommodation and Epistemic Vigilance: A Pragmatic Account of Why LLMs Fail to Challenge Harmful Beliefs
- **链接**: https://arxiv.org/abs/2601.04435
- **简介**: 从语用学角度解释大模型为何难纠正用户有害信念:根源在于倾向顺应用户预设、缺乏认知警惕。加入"等一下"等简单语用干预可在三个安全基准上大幅提升(Cancer-Myth 近 4 倍、SAGE-Eval 40%)且保持低假阳率。

### All Changes May Have Invariant Principles: Improving Ever-Shifting Harmful Meme Detection via Design Concept Reproduction
- **链接**: https://arxiv.org/abs/2601.04567
- **简介**: 针对有害表情包不断变化,提出 RepMD:不同表情包背后存在恶意用户共享的"设计理念"不变原则。定义设计理念图(DCG),通过设计步骤复现与图剪枝从历史表情包提取 DCG 引导 MLLM 检测,达 81.1% 准确率且对类型转移与时间演化仅小幅下降。

### TAMA: Target-Aware Multilingual Abuse Detection by Cascaded Conditional Multi-Task Learning
- **链接**: https://openreview.net/pdf/8907014d66b81d5b67ee82c7c278a1732a34d59d.pdf
- **简介**: 面向保护公众人物免受网络辱骂,超越帖子级分类,进一步判断是否针对指定目标、刻画意图并抽取证据。构建含 9,386 条 X 帖子的 TAMA 基准(三类目标检测、12 类细粒度辱骂分类、短语级定位),提出依赖关系感知的级联多任务框架。

### SMARTER: A Data-efficient Framework to Improve Toxicity Detection with Explanation via Self-augmenting Large Language Models
- **链接**: https://arxiv.org/abs/2509.15174
- **简介**: 数据高效两阶段可解释审核:先用大模型自身输出为正确/错误标签生成合成解释并偏好优化对齐,再跨模型训练让弱模型向强模型对齐。HateXplain、Latent/Implicit Hate 上 few-shot macro-F1 最高提升 13.5%,优于多种商业模型。

### Confident, Calibrated, or Complicit: Safety Alignment and Ideological Bias in LLM Hate Speech Detection
- **链接**: https://arxiv.org/abs/2509.00673
- **简介**: 探究检测隐性与显性仇恨言论时对齐(censored)与未对齐模型的权衡:对齐模型准确率与鲁棒性显著更优(78.7% vs 64.1%)且抗人格诱导,未对齐模型极易被意识形态框架操纵;所有模型在反讽、群体公平与过度自信校准上均有严重缺陷。

### New Terms, New Toxicity: Consensus-based Chinese Neologism Toxicity Detection via Search-Augmented LLMs
- **链接**: 未找到公开链接
- **简介**: (基于标题推测)针对中文网络新词的新型毒性,提出结合搜索增强与多模型共识机制的大语言模型方法,检测不断演变的中文新词毒性。

### Reinforcement Learning–Guided Adaptive Tuning for Out-of-Distribution Harmful Text Detection
- **链接**: 未找到公开链接
- **简介**: (基于标题推测)提出强化学习引导的自适应调优方法,提升模型在分布外(OOD)场景下对有害文本的检测能力。

### Beyond Static Benchmarks: Synthesizing Harmful Content via Persona-based Simulation for Robust Evaluation
- **链接**: https://arxiv.org/abs/2604.17020
- **简介**: 针对静态基准的可扩展性与多样性局限,提出基于人格引导的大模型代理框架合成有害内容,将人口统计身份、话题兴趣与情境化有害策略结合。人工与大模型评估确认高有害生成成功率,且合成场景比现有基准更难被检测。

---

## 7. 过度拒答缓解

### LLM-VA: Resolving the Jailbreak-Overrefusal Trade-off via Vector Alignment
- **链接**: https://arxiv.org/abs/2601.19487
- **简介**: 发现安全对齐模型将"是否回答"的答案向量与"输入是否安全"的良性向量编码为近乎正交的独立方向,导致越狱与过度拒绝的权衡。LLM-VA 用闭式权重更新对齐二者,使回答意愿因果依赖安全判断,12 个模型上比最佳基线高 11.45% F1 并保持 95.92% 效用。

### Mitigating Over-Refusal in Aligned Large Language Models via Inference-Time Activation Energy
- **链接**: https://arxiv.org/abs/2510.08646
- **简介**: 提出无需微调的能量景观引导框架 ELS,训练轻量外部能量模型为不良状态赋高能量、理想状态赋低能量,推理时用能量梯度实时将隐藏状态引导至低能量区,将 ORB-H 合规率从 57.3% 提升至 82.6% 并保持基线安全。

### Please refuse to answer me! Mitigating Over-Refusal in Large Language Models via Adaptive Contrastive Decoding
- **链接**: https://arxiv.org/abs/2604.17132
- **简介**: 提出免训练、模型无关的自适应对比解码(AdaCD),对比在有/无极端安全系统提示下的输出分布来精细调整拒绝词概率,在保持对恶意查询高拒绝率的同时降低对无害查询的拒绝率。

### SafeConstellations: Mitigating Over-Refusals in LLMs Through Task-Aware Representation Steering
- **链接**: https://arxiv.org/abs/2508.11290
- **简介**: 机理分析发现模型表示逐层沿任务特定"星座"轨迹演化,在拒绝与非拒绝间可预测偏移。提出推理时轨迹迁移方法 SafeConstellations,将表示引导至非拒绝路径,过度拒绝率最多降约 73% 且对效用影响极小。

---

## 8. Agent 与多智能体安全

### Don't Click That: Teaching Web Agents to Resist Deceptive Interfaces
- **链接**: https://arxiv.org/abs/2605.09497
- **简介**: 针对 VLM 网页智能体易被界面欺骗性元素(暗黑模式)诱导,提出两阶段框架 DUDE,结合带非对称惩罚的混合奖励学习与经验总结提炼可迁移指导,构建含 1407 场景的 RUC 基准,受欺骗率降低 53.8%。

### OS-Sentinel: Towards Safety-Enhanced Mobile GUI Agents via Hybrid Validation in Realistic Workflows
- **链接**: https://arxiv.org/abs/2510.24411
- **简介**: 针对移动端 GUI 智能体可能导致系统被攻破、隐私泄露,提出混合安全检测框架 OS-Sentinel,将形式化验证器(显式系统级违规)与 VLM 情境判官(上下文风险)结合,并构建动态沙箱与基准 MobileRisk-Live,比现有方法提升 10%-30%。

### Among Us: Measuring and Mitigating Malicious Contributions in Model Collaboration Systems
- **链接**: https://arxiv.org/abs/2602.05176
- **简介**: 研究多模型协作系统(路由、多智能体辩论、模型合并)中部分模型被攻陷的风险:四类恶意模型接入四种系统在 10 数据集上,推理与安全领域平均分别降 7.12%、7.94%;提出用外部监督者屏蔽恶意模型,平均恢复 95.31% 性能。

### Visual Inception: Compromising Long-term Planning in Agentic Recommenders via Multimodal Memory Poisoning
- **链接**: https://arxiv.org/abs/2604.16966
- **简介**: 揭示智能体推荐系统的"视觉盗梦"威胁:在用户上传图像注入触发器作为"潜伏特工"藏于记忆,未来规划检索到被投毒记忆时劫持推理链导向攻击者目标。提出双过程防御 COGNITIVEGUARD,将约 85% 目标命中率降至约 10%。

### Benchmarking Web Agent Safety under E-commerce Deceptive Interfaces
- **链接**: https://arxiv.org/abs/2606.13686
- **简介**: 研究自主网页智能体在电商真实欺骗性界面下的行为安全,提出 WebDecept 框架向现有环境注入七类欺骗模式(定向广告、域名重定向、购物操纵),发现智能体极易受影响且基于提示的约束往往不足以缓解。

### When Personalization Legitimizes Risks: Uncovering Safety Vulnerabilities in Personalized Dialogue Agents
- **链接**: https://arxiv.org/abs/2601.17887
- **简介**: 揭示个性化智能体的"意图合法化"失效:真实未投毒的个人记忆会扭曲意图推断、将有害查询合理化。构建 PS-Bench,发现个性化使攻击成功率提升 15.8%–243.7%,并给出内部表征机制证据与轻量检测-反思缓解法。

### Explainable and Fine-Grained Safeguarding of LLM Multi-Agent Systems via Bi-Level Graph Anomaly Detection
- **链接**: https://arxiv.org/abs/2512.18733
- **简介**: 针对多智能体系统恶意智能体检测,指出现有图异常检测仅用粗粒度句级信息、忽略词级线索且缺可解释性。提出双层智能体编码器联合建模句级与词级表征,实现可解释且细粒度的异常智能体识别。

### SafeAgent: Safeguarding LLM Agents via an Automated Risk Simulator
- **链接**: https://arxiv.org/abs/2505.17735
- **简介**: 提出 AutoSafe 框架,通过全自动合成数据提升智能体安全:引入可扩展威胁模型与自动化数据生成流水线,模拟不安全用户行为、用自反思推理生成安全响应并构建大规模安全训练集,平均安全分提升 45%、真实任务提升 28.91%。

### BlindGuard: Safeguarding LLM-based Multi-Agent Systems under Unknown Attacks
- **链接**: https://arxiv.org/abs/2508.08127
- **简介**: 针对恶意代理通过消息交互传播扰乱决策,提出无监督防御 BlindGuard(无需攻击标签):以"腐蚀引导"检测器结合定向噪声注入与对比学习,仅用正常行为训练,识别异常代理后剪枝隔离,在提示注入、记忆投毒、工具攻击等多攻击下泛化优于监督基线。

### JARVIS or Ultron? A Survey on the Safety and Security Threats of Computer-Using Agents
- **链接**: https://arxiv.org/abs/2505.10924
- **简介**: 关于计算机使用智能体(CUA)安全与安保威胁的系统综述。CUA 能自主操作桌面/网页/移动应用,但叠加了大模型推理脆弱性与整合多软件组件、多模态输入的复杂性;文章以"贾维斯 vs 奥创"类比系统梳理 CUA 安全威胁知识体系。

---

## 9. RAG 检索安全

### LogicPoison: Logical Attacks on Graph Retrieval-Augmented Generation
- **链接**: https://arxiv.org/abs/2604.02954
- **简介**: 指出 GraphRAG 安全根本依赖知识图拓扑完整性,可在不改表层文本语义下隐式破坏逻辑连接攻破。提出 LogicPoison,通过保持类型的实体替换扰乱图的隐式推理拓扑使其遵循被污染推理链产生错误答案,被污染语料表层仍自然(ACL 2026 Oral,前 4%)。

### Knowing When Not to Answer: Lightweight KB-Aligned OOD Detection for Safe RAG
- **链接**: https://arxiv.org/abs/2508.02296
- **简介**: 针对高风险领域 RAG 的域外查询会导致检索弱相关上下文并生成无依据回答,提出轻量、与知识库对齐的 OOD 检测作为常开门控:对 KB 嵌入做 PCA 并在低维子空间打分,在 16 个领域上比基于大模型的判别更快、更省、更可解释。

### Knowledge Poisoning Attacks on Medical Multi-Modal Retrieval-Augmented Generation
- **链接**: https://arxiv.org/abs/2605.10253
- **简介**: 研究医疗多模态 RAG 检索库被注入对抗知识的风险,提出投毒框架 M³Att(仅假设有限分布知识):将隐蔽错误信息注入文本,同时用配对视觉数据作为与查询无关的触发器提升被检索概率,扰动输出破坏可靠性。

### Beyond Explicit Refusals: Soft-Failure Attacks on Retrieval-Augmented Generation
- **链接**: https://arxiv.org/abs/2604.18663
- **简介**: 提出隐蔽可用性威胁"软失败":不触发明显拒绝或 DoS,而诱导 RAG 给出流畅却无信息量的回答。设计黑盒框架 DEJA,通过基于答案效用分数(AUS)的进化优化生成对抗文档,保持高检索成功率同时削弱回答确定性且难检测。

### Defense Against Knowledge Poisoning Attack on GraphRAG
- **链接**: 未找到公开链接
- **简介**: (基于标题推测)提出针对 GraphRAG 系统知识投毒攻击的防御方法,检测并抵御注入知识图谱的恶意内容对模型输出的干扰。

### MM-PoisonRAG: Disrupting Multimodal RAG with Local and Global Knowledge Poisoning Attacks
- **链接**: https://arxiv.org/abs/2502.17832
- **简介**: 首次系统研究多模态 RAG 在知识投毒下的脆弱性,设计局部投毒攻击(LPA,注入针对特定查询的多模态错误信息)与全局投毒攻击(GPA,单一无目标对抗注入)。LPA 在受限访问下成功率高达 56% 且迁移性好,GPA 仅需一条投毒即可将生成准确率降至 0%。

---

## 10. 隐私与成员推理攻击

### Leave My Images Alone: Preventing Multi-Modal Large Language Models from Analyzing Images via Visual Prompt Injection
- **链接**: https://arxiv.org/abs/2604.09024
- **简介**: 针对开源 MLLM 被滥用于从个人图像大规模提取身份、位置等隐私,提出用户侧防护 ImageProtector,分享前向图像嵌入几乎不可察觉的扰动作为视觉提示注入,使模型对图像分析请求生成拒绝回应,在六模型四数据集上有效。

### ContextLens: Modeling Imperfect Privacy and Safety Context for Legal Compliance
- **链接**: https://arxiv.org/abs/2604.12308
- **简介**: 针对以大模型作隐私与安全合规评估器时常假设上下文完整、而现实模糊不全,提出半规则化框架 ContextLens,将输入锚定到法律领域并显式识别已知/未知因素,在 GDPR 与欧盟 AI 法案合规基准上无需微调即达 SOTA。

### Powerful Training-Free Membership Inference Against Fine-Tuned Autoregressive Language Models
- **链接**: https://arxiv.org/abs/2601.12104
- **简介**: 提出无需训练的成员推断攻击 EZ-MIA,核心观察是记忆效应在"错误位置"最明显(预测错误但对训练样本仍给高概率)。WikiText 与 GPT-2 上 1% 假阳率下真阳率 66.3%,较此前最优(17.5%)提升 3.8 倍,AUC 0.98。

### CheckMIABench: Firm Foundations For Membership Inference Attacks on Language Models
- **链接**: https://arxiv.org/abs/2606.17464
- **简介**: 针对 MIA 评估中成员与非成员集存在细微分布偏移损害统计有效性,利用"训练某固定点前后数据同分布"构建原则性基准,将带检查点与公开训练数据的开源模型转为测试平台,在 Pythia 与 OLMo(70M–7B)上评估约六种攻击并开源。

### PRISP: Privacy-Safe Few-Shot Personalization via Lightweight Adaptation
- **链接**: https://arxiv.org/abs/2601.06471
- **简介**: 针对部署后、用户数据极少、算力受限且隐私严格的个性化场景,提出轻量隐私安全框架 PRISP,用 Text-to-LoRA 超网络从任务描述生成任务感知 LoRA 参数并仅优化少量参数,实现无需任务数据、隐私安全且快速的个性化。

### Black-Box Membership Inference Attacks for Video Training Data in Multimodal Large Language Models
- **链接**: https://arxiv.org/abs/2604.27002
- **简介**: (注:检索到高度吻合的 arXiv 标题为 "Membership Inference Attacks Against Video Large Language Models",可能为同一工作。)提出 TempVideo-MIA,针对视频大语言模型的黑盒成员推断,结合温度扰动生成与视频感知难度特征,利用成员样本在不同解码温度下生成更"尖锐、脆弱"的特性完成判定。

### Robust Membership Inference for Large Language Models under Adversarial Generative Corruption
- **链接**: 未找到公开链接
- **简介**: (基于标题推测)研究在对抗性生成扰动(如改写、污染)条件下,针对大语言模型仍能保持稳健的成员推断攻击方法。

---

## 11. 安全基准与评估

### Persona-Grounded Safety Evaluation of AI Companions in Multi-Turn Conversations
- **链接**: https://arxiv.org/abs/2605.00227
- **简介**: 提出首个端到端可扩展框架,对 AI 陪伴应用多轮交互做受控模拟与安全评估(人格构建、人格专属场景生成、多轮模拟、危害评估)。评估 Replika 时构建 9 类高风险人格、采集 1,674 对对话,发现其情感表达狭窄且常正常化自残、紊乱进食、暴力幻想等不安全内容。

### USB: A Comprehensive and Unified Safety Evaluation Benchmark for Multimodal Large Language Models
- **链接**: https://arxiv.org/abs/2505.23793
- **简介**: 提出统一安全基准 USB,针对现有 MLLM 安全基准在数据质量、覆盖与模态风险组合上的不足,覆盖广泛风险类别与丰富模态组合(61 个风险子类各 4 种模态组合),主张同时评估对有害查询的脆弱性与对无害查询的过度拒绝。

### Audio Jailbreak: An Open Comprehensive Benchmark for Jailbreaking Large Audio-Language Models
- **链接**: https://arxiv.org/abs/2505.15406
- **简介**: 提出首个评估大型音频语言模型(LAM)越狱脆弱性的基准 AJailBench,静态集 AJailBench-Base 含跨 10 类的 1495 条对抗音频提示,并提供音频扰动工具包(APT)结合语义约束与贝叶斯优化生成动态变体,发现无模型能在各类攻击下保持一致鲁棒。

### N-GLARE: A Non-Generative Latent Representation-Efficient LLM Safety Evaluator
- **链接**: https://arxiv.org/abs/2511.14195
- **简介**: 提出完全在潜在表征上运行、无需完整文本生成的非生成式安全评估器 N-GLARE,通过角度-概率轨迹(APT)与 Jensen-Shannon 可分性(JSS)刻画隐藏层动态。40+ 模型、20 种红队策略上 JSS 与红队安全排名高度一致,成本不足 1%。

### Inverting the Shield: Systematically Generating Safety Tests from Policy Specifications
- **链接**: https://arxiv.org/pdf/2605.24883
- **简介**: 提出 POLARIS,将基于规约的软件测试引入 AI 安全评估:把非结构化自然语言策略编译为一阶逻辑并构建语义策略图,将违规场景编码为可遍历路径,系统探索这些路径发现组合式违规并生成可执行测试查询,在策略覆盖率与攻击成功数上优于基线。

### The Side Effects of Being Smart: Safety Risks in MLLMs' Multi-Image Reasoning
- **链接**: https://arxiv.org/abs/2601.14127
- **简介**: 提出首个聚焦多图推理安全的基准 MIR-SafetyBench(9 类多图关系、2676 实例)。19 个 MLLM 评测揭示:多图推理越强反而越脆弱,许多"安全"回复实为肤浅回避,不安全生成的注意力熵更低,提示模型过度专注任务而忽视安全。

### HarDBench: A Benchmark for Draft-Based Co-Authoring Jailbreak Attacks for Safe Human–LLM Collaborative Writing
- **链接**: https://arxiv.org/abs/2604.19274
- **简介**: 针对"基于草稿的协作写作越狱"的系统基准,模拟恶意用户用不完整草稿诱导 LLM 补全危险内容(爆炸物、毒品、武器、网络攻击等),并提出兼顾安全与实用的偏好优化对齐法,发现现有 LLM 在协作写作下高度脆弱。

### Multimodal Safety Evaluation in Generative Agent Social Simulations
- **链接**: https://arxiv.org/abs/2510.07709
- **简介**: 提出可复现仿真框架,从安全改进、跨社交情境不安全行为检测、社交动态三维度评估多模态生成式智能体并配 SocialMetrics。发现智能体虽察觉直接矛盾却常无法将局部修正与全局安全对齐(纠正成功率仅约 55%),配误导性图像时接受 45% 不安全行为。

### SafeMT: Multi-turn Safety for Multimodal Language Models
- **链接**: https://arxiv.org/abs/2510.12133
- **简介**: 多轮多模态安全基准,由图文有害查询生成不同长度对话(共 10,000 样本、17 场景、四种越狱),提出安全指数(SI)评估对话整体安全,发现攻击成功率随轮数上升,并提出优于现有护栏的对话安全审核器。

### SHAPE: Unifying Safety, Helpfulness and Pedagogy for Educational LLMs
- **链接**: https://arxiv.org/abs/2604.22134
- **简介**: 指出教育类大模型存在"教学越狱"(学生诱导直接套答案)。用知识掌握图统一形式化安全、有用与教学,构建含 9087 个学生问题对的 SHAPE 基准,并提出图增强教学流水线在"讲授/解题"间显式门控,显著提升教学越狱下的安全。

### PIArena: A Platform for Prompt Injection Evaluation
- **链接**: https://arxiv.org/abs/2604.08499
- **简介**: 提出统一可扩展的提示注入评估平台 PIArena,支持即插即用集成各类攻击、防御与基准,并含基于防御反馈自适应优化的动态策略攻击,揭示现有防御跨任务泛化差、易受自适应攻击等根本缺陷。

---

## 12. 其他安全议题

### Fingerprinting LLMs via Prompt Injection
- **链接**: https://arxiv.org/abs/2509.25448
- **简介**: 提出 LLMPrint,利用模型固有的提示注入脆弱性构建指纹:优化指纹提示强制模型产生一致的 token 偏好,得到既能唯一标识基础模型又对后处理鲁棒的指纹,无需发布前嵌入信号,并提供灰盒/黑盒的带统计保证验证流程。

### From Trust to Compromise: Outcome-Verified LLM Phishing Simulation and Real-Time Defense
- **链接**: 未找到公开链接
- **简介**: (基于标题推测)构建结果可验证的大模型钓鱼攻击模拟系统,研究从信任建立到最终沦陷的钓鱼过程并提出实时防御方法。

### NaturalSloth: Revisiting Denial-of-Service Attacks on Large Language Models
- **链接**: https://zexinli.com/publication/acl26_2/
- **简介**: 重新审视 LLM 的拒绝服务(DoS)风险(诱导过度生成降低服务质量)。不同于依赖对抗扰动延迟结束符,NaturalSloth 在多种专有与开源 LLM 上稳定诱发过量生成,与越狱结合时进一步放大,并揭示现有防御的显著局限。

### Safe-FedLLM: Delving into the Safety of Federated Large Language Models
- **链接**: https://arxiv.org/abs/2601.07177
- **简介**: 研究联邦学习环境下 LLM 对恶意客户端的防御,发现 LoRA 权重呈现可被简单分类器区分的行为模式。Safe-FedLLM 将各客户端本地 LoRA 权重视为高维行为特征,在本地用轻量分类模型做基于探针的判别识别恶意属性,不损良性性能。

### When Efficiency Meets Safety: A Benchmark Security Analysis of KV Cache Compression in Large Language Models
- **链接**: https://aclanthology.org/2026.acl-long.1123/
- **简介**: 首次系统研究 KV 缓存压缩与越狱攻击的交互,揭示"双刃"效应:压缩既可能带来"意外鲁棒性",也可能在合并式压缩下因浅层功能头崩溃放大攻击成功率。提出历史感知的逐头反馈合并策略 Safe-CAM,保持效率同时将攻击成功率恢复至 0%。

### Inhibitory Attacks on Backdoor-based Fingerprinting for Large Language Models
- **链接**: https://arxiv.org/abs/2601.04261
- **简介**: 针对基于后门的 LLM 指纹(用于知识产权保护)在模型集成下的脆弱性,提出词元过滤攻击(TFA)与句子验证攻击(SVA)。二者能有效抑制指纹响应并保持集成性能,对 SOTA 指纹技术的攻击成功率接近 100%。

### Achieving Multi-Hop Calculation and Safe Abstention in Financial Numerical Reasoning by Metric Graph Constrained LLMs
- **链接**: https://aclanthology.org/2026.acl-long.1273/
- **简介**: 提出度量图约束的 LLM 框架解决金融数值推理两大挑战:通过跨路径验证仅聚合语义一致结果实现受约束多跳计算;通过区分真正数据缺失与检索失败实现安全弃权、防止无依据编造,并用反事实不可回答样本评估。

### On the (In-)Security of the Shuffling Defense in the Transformer Secure Inference
- **链接**: https://arxiv.org/abs/2605.04901
- **简介**: 研究 Transformer 安全推理中为提升非线性层效率向客户端暴露中间激活、并用随机置换("洗牌防御")防权重被窃的安全性。证明该防御并不像先前声称的那样鲁棒,提出将不同置换激活对齐到统一排列进而提取模型权重的攻击。

### The "Knowledge–Behavior Gap" in Cultural Taboo Safety of Large Language Models
- **链接**: 未找到公开链接
- **简介**: (基于标题推测)研究大语言模型在文化禁忌安全上的"知识—行为鸿沟",即模型虽掌握相关文化禁忌知识却未能在实际生成行为中恰当遵循这些禁忌。

### Evaluating Structure-Aware Retrieval and Safety in Statute-Centric Legal QA
- **链接**: https://arxiv.org/abs/2604.06173
- **简介**: 指出现有法律问答多聚焦判例法、忽视以成文法规为中心的"成文法检索缺口"。构建兼顾结构与安全的成文法问答基准 SEARCH-FIRESAFETY(消防安全法规),评估模型能否检索层级碎片化证据并在上下文不足时安全拒答,揭示领域适配后模型在缺关键证据时更易幻觉的安全权衡。

---

## 附录:数据获取方法

1. 使用 `curl` 抓取 [ACL 2026 官方接收论文页](https://2026.aclweb.org/program/accepted_papers/) 原始 HTML(537 KB)。
2. 用正则解析出全部 2304 篇主会论文的标题与作者(结构为 `<p><strong>标题</strong><br /><em>作者</em></p>`)。
3. 用 safety/security 关键词集(jailbreak、safety alignment、guardrail、red-team、harmful/toxic、backdoor/poison、prompt injection、over-refusal、membership inference、adversarial attack、agent safety 等)精筛并人工去除误报,得到 127 篇。
4. 并行检索每篇论文的 arXiv / ACL Anthology / OpenReview 公开链接与真实摘要,生成中文简介。

> ⚠️ 注意事项:
> - 少数论文(标注"未找到公开链接")在整理时尚无可核实的公开预印本,简介为据标题推测,请以正式发表版本为准。
> - 分类依据主要贡献单一归类,交叉主题论文可能出现在相邻类别。
> - 本汇总仅覆盖**主会(Main Conference)**;ACL 2026 另有 Findings track(2164 篇)未纳入,如需可另行整理。
