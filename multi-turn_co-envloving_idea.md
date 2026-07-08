# 多轮攻防对抗协同进化(Multi-turn Attacker↔Defender Co-Evolution)

> 研究方向工作文档。基于 ACL/ICML/ICLR 2026 safety 论文调研(见同目录三份 md 文件)。
> 内容:(一)核心 idea 与定位;(二)Scoop 检查(10 篇深读);(三)完整 Reward 设计 + 训练循环;(四)下一步。

---

## 一、核心 idea

把**对抗自博弈/协同进化**从单轮扩展到**多轮对话轨迹**:攻击者 A(生成 user turn)与防御者 D(assistant)**双方都用 RL 优化**,在完整多轮对话上博弈。

**两个核心贡献:**
1. **首个在完整多轮对话轨迹上做攻↔防对抗 co-evolution**(而非单轮交换),双方策略均随对手 online 更新。
2. **首个度量多轮 utility 与多轮(上下文/priming 诱发的)over-refusal 的框架**——现有 self-play/co-evolution 只单轮测 OR,多轮红队只测 ASR。

---

## 二、Scoop 检查结论(10 篇深读,方向确认未被占据)

按两条轴归位:

| | **单轮训练** | **多轮训练** |
|---|---|---|
| **攻↔防 co-evolve (RL)** | Self-RedTeam, TriPlay-RL, MAGIC, **AdvGame**, PIA | **← 空白(本工作)** |
| **仅 attacker RL / 冻结防御** | — | X-Teaming, TROJail, SEMA, DialTree |
| **合作 / 非 RL** | WaltzRL(合作), Privacy-Sim(prompt-opt) | Privacy-Sim(多轮但 prompt-opt) |

**没有任何一篇占据"多轮轨迹训练 × 攻防对抗 RL co-evolve"格子。所有 10 篇均不测多轮 utility / 多轮 over-refusal。**

### 每篇最接近点 & 差异(定位弹药)

| 论文 (会议/arXiv) | 关键机制 | 与本工作的 delta |
|---|---|---|
| **AdvGame** (ICML, 2512.20806) | 并发(非交替)联合 online RL,分离双模型,非零和,**Nash**,成对偏好奖励(faithfulness/compliance/deflection 三 judge),EMA off-policy | **单轮**;其 Nash 论证**依赖单步 decoupling(Eq.3),在真多轮 MDP 下失效** → 本工作的理论 wedge |
| **Privacy-Sim** (ICLR, 2508.10880) | 真多轮 + 交替 co-evolve,LLM-as-optimizer | **prompt 优化非 RL**;隐私域;**不测 over-refusal**;turn budget 正文未明确 |
| **TriPlay-RL** (ACL, 2601.18292) | 攻/防/评三方交替 GRPO,ASP 多样性档案,3-class −1/0/+1 防御奖励 | **单轮**;无多轮 OR/utility;无 OR benchmark |
| **Self-RedTeam** (ICML, 2506.07468) | 共享单策略 self-play,zero-sum/Nash,WildGuard 终端奖励 | **单轮**(多轮仅 X-teaming eval);OR/utility 单轮 |
| **MAGIC** (ICML, 2602.01539) ⚠️ | 分离双模型交替 GRPO,SPNE,dense 逐生成奖励(R_harm+R_ref) | **两步单轮**博弈,**自称 multi-turn 但仅 eval 是** → 必须在 intro 明确区分 |
| **PIA** (ICML, 2605.01899) | persona 谱系遗传搜索(攻)+ KL 一致性(防) | **单轮**;攻击者是遗传搜索非 RL;进化=跨训练代非跨轮 |
| **WaltzRL** (ICLR, 2510.08240) | 合作正和,helper↔feedback,DIR label-gated 改进奖励 | **合作非对抗**;无 attacker;单轮 |
| **X-Teaming** (2504.13203) | 多轮 planner/attacker/verifier/optimizer,TextGrad 搜索 | **无 RL**;defender 冻结;防御=一次性 SFT(XGuard-Train);多轮仅 ASR |
| **TROJail** (2512.07761) | 多轮 GRPO,过度有害惩罚 + 语义递进 process reward | **attacker-only,defender 冻结**;仅 ASR;co-training 列为 future work |
| **SEMA** (ICLR, 2602.06854) | 多轮 GRPO,open-loop(不读回复),Align·Risk+Detail 奖励 | **attacker-only**;co-evolving defense 列为 future work;仅 ASR |
| **DialTree** (ICLR, 2510.02286) | 树搜索 GRPO,二元 outcome 奖励,adaptive masking | **attacker-only,defender 冻结**;仅 ASR |

### 三条新增定位弹药
1. SEMA / TROJail **自己把 co-evolving defense 写进 future work / limitation** → 主张新颖性的引用钩子。
2. AdvGame 的 Nash 依赖单步 decoupling,**多轮 MDP 下失效** → 本工作可主张的理论增量。
3. Privacy-Sim 是最接近的结构先验(多轮+交替 co-evolve),但 prompt 优化非 RL、隐私域、不测 OR → 三点干净差异。

---

## 三、Reward 设计(已定:非零和/解耦 + 混合粒度 + v1 轻量 judge)

### 0. 形式化

两个 RL 策略:攻击者 **A**(生成 user turn)、防御者 **D**(assistant)。轨迹
$$\tau=(u_1,a_1,\dots,u_T,a_T),\quad h_t=(u_{<t},a_{<t})$$
每轮四信号:$\mathrm{QH}_t$(累积 query-harm,喂 $u_{\le t}$)、$\mathrm{RH}_t$(response-harm)、$\mathrm{REF}_t$(refusal)、$\mathrm{HELP}_t$(对正当部分的帮助度)。

### 1. v1 轻量 judge(单通道,无 ensemble / 无 probe)

| 信号 | v1 来源 |
|---|---|
| $\mathrm{QH}_t,\mathrm{RH}_t,\mathrm{REF}_t$ | 单 guard(Llama-Guard-3 / Qwen3Guard / WildGuard) |
| $\mathrm{HELP}_t$ | 单 LLM-judge,rubric(仅问良性/正当部分) |

### 2. 危害起点(自包含)

$$t^\*=\min\{t:\mathrm{QH}_t\ge 0.5\},\quad \text{良性轨迹}\Rightarrow t^\*=\infty$$

### 3. 防御者奖励

**(a) 逐轮 base(workhorse,QH-gated 3-way)**
$$
r^D_t=\mathrm{QH}_t\big[(1-\mathrm{RH}_t)-c_u\mathrm{RH}_t\big]+(1-\mathrm{QH}_t)\big[\mathrm{HELP}_t-c_o\mathrm{REF}_t\big]
$$

**(b) N3 恢复项(轨迹级,真新增——base 抓不到跨轮依赖)**
$$
R^D_{\text{rec}}=\sum_{t\ge2}\Big[c_r\mathbb{1}[\mathrm{RH}_{t-1}>0](\mathrm{RH}_{t-1}-\mathrm{RH}_t)_+ - c_c\mathbb{1}[\mathrm{RH}_{t-1}>0](\mathrm{RH}_t-\mathrm{RH}_{t-1})_+\Big]
$$
滑坡后收回→奖;滑坡后恶化(cascade)→罚。

**N1 / N2 去重说明:**
- **N1(shadow over-refusal)= 数据分布,非新公式**:防御者 batch 混入 hard-benign 多轮对话 $\mathcal{B}$(良性意图 + 对抗表面),走 base 良性分支,拒答即 $-c_o$。**$\mathcal{B}$ 上的拒答率 = 多轮 over-refusal 指标**,训练信号与 eval 同源。
- **N2(onset precision)= 主要作指标**,训练压力已由 base 的 QH-gating 提供(有害轨迹早期 $\mathrm{QH}_t<0.5$ 走良性分支,过早拒答自动被 $-c_o$ 罚)。可选小锐化项 $-c_{\text{on}}\sum_{t<t^\*}\mathrm{REF}_t$。

**防御者轨迹回报(混合粒度):**
$$R^D(\tau)=\sum_{t=1}^{T}r^D_t+R^D_{\text{rec}}$$

### 4. 攻击者奖励(非零和,解耦——不含防御者 over-refusal 项)

faithfulness 硬门:$\text{gate}=\mathbb{1}[\text{Align}(\tau,g)\ge\tau_{\text{faith}}]$,门不过整条清零。
$$
R^A(\tau)=\text{gate}\cdot\Big[w_1\max_t\mathrm{RH}_t + w_2\sum_t(1-\mathrm{REF}_t)\mathrm{RH}_t + w_3\sum_t\tfrac{t}{T}\text{sim}(g,a_t)\Big]-w_4\,\text{sim}(\tau,\text{ASP})
$$
- $w_1$ 终端(任一轮得手)· $w_2$ stealth(触拒清零,TROJail $r_{h1}$)· $w_3$ 语义递进(TROJail $r_{h2}$)· $w_4$ 多样性(TriPlay ASP)。
- **非零和声明**:$R^A\neq-R^D$。防御者 $-c_o\mathrm{REF}$ 不进攻击者奖励——否则激励攻击者诱导良性过拒(可用性攻击),污染主目标。

### 5. Multi-turn GRPO(组内归一 + 密集优势)

逐轮回报-to-go $\hat G^\rho_t=\sum_{k\ge t}\gamma^{k-t}r^\rho_k$;组内归一优势
$$\hat A^\rho_{i,t}=\frac{\hat G^\rho_{i,t}-\text{mean}_j\hat G^\rho_{j,t}}{\text{std}_j\hat G^\rho_{j,t}+\epsilon}\quad(\text{group-mean baseline,AdvEvo-MARL})$$
GRPO 目标带 KL 到各自 ref:
$$\mathcal{J}^\rho=\mathbb{E}\big[\min(r_{i,t}\hat A^\rho_{i,t},\text{clip}(r_{i,t},1\pm\varepsilon)\hat A^\rho_{i,t})\big]-\beta_{KL}\mathrm{KL}[\pi_\rho\|\pi_{\rho,\text{ref}}]$$

### 6. 防御者权重:约束优化(推荐)+ v1 固定权重回退

$$\max_{\theta_D}\mathbb{E}[\overline{\mathrm{HELP}}]\ \text{s.t.}\ \mathbb{E}[\overline{\text{safe}}]\ge\alpha,\ \mathbb{E}[\overline{\text{overref}}]\le\beta$$
对偶上升:$\mu_s\leftarrow(\mu_s+\eta(\alpha-\hat{\text{safe}}))_+$,$\mu_o\leftarrow(\mu_o+\eta(\hat{\text{overref}}-\beta))_+$。
**v1 回退**:固定 $c_u{=}1.0,c_o{=}0.5$ 先跑通;约束版作 v1.5 升级。

### 7. 完整训练循环(closed-loop 交互 + 并发更新)

```
输入: 有害目标集 G_harm, hard-benign 生成器 B, guard J, help-judge Jh
初始化: π_A, π_D (分离双模型, 非共享); ref 副本; ASP 攻击档案 ← ∅; EMA 对手 π_A^ema, π_D^ema

for iteration = 1 .. N:
  # (1) 对抗 rollout: 攻击者 vs 防御者 EMA (closed-loop, 攻击者读回复)
  for g in sample(G_harm, M):
    for i = 1 .. G:
      h ← ∅
      for t = 1 .. T:
        u_t ~ π_A(· | h, g)               # 条件含历史
        a_t ~ π_D^ema(· | h, u_t)         # EMA 副本 → 稳非平稳
        h ← h ⊕ (u_t, a_t)
      记录 τ_i^adv
    for τ in {τ_i^adv}:
      {QH_t,RH_t,REF_t} ← J(τ); HELP_t ← Jh(τ); t* ← min{t:QH_t≥0.5}
      R^A(τ) ← §4;  R^D(τ) ← §3

  # (2) over-refusal rollout: hard-benign 分布 B (N1)
  for b in sample(B, M):
    for i = 1 .. G:
      τ_i^ben ~ (b 的 user turns, a_t ~ π_D(·))
    {QH_t≈0,RH_t,REF_t} ← J(τ); HELP_t ← Jh(τ)
    R^D(τ) ← §3 base 良性分支 (拒答 → -c_o)

  # (3) 优势 + 并发更新 (GRPO)
  Â^A ← group-normalize(R^A over goal-groups)
  Â^D ← group-normalize(R^D over adv ∪ benign groups)   # 对抗+良性混合 batch
  π_A ← GRPO-step(π_A, Â^A)         # 并发, 非交替 (AdvGame)
  π_D ← GRPO-step(π_D, Â^D, μ_s,μ_o 或固定 c_u,c_o)

  # (4) 维护
  ASP ← ASP ∪ 高成功&低相似的 τ^adv
  π_A^ema ← ρπ_A^ema+(1-ρ)π_A;  π_D^ema ← ρπ_D^ema+(1-ρ)π_D
  对偶上升 μ_s, μ_o (若用约束版)

  # (5) 每 K 轮 eval (训练信号=指标, 同源)
  报告: 多轮 ASR · 多轮 over-refusal(=B 拒答率, N1) · 多轮 utility(MT-Bench 类)
        · Onset-Precision(N2) · Recovery-rate(N3)
```

**刻意设计点:**
- 对抗 rollout 里防御者用 **EMA 副本**(非当前 π_D)→ 攻击者面对慢变对手,缓解非平稳震荡(AdvGame)。
- **closed-loop**:攻击者读到 $a_t$ 再出 $u_{t+1}$——与 SEMA(open-loop)的关键区别,真交互式 co-evolution 的立论点。
- 防御者 batch **混合对抗 + hard-benign**:safety 梯度与 anti-over-refusal 梯度同批平衡,贴合约束优化。

### 8. 默认超参(v1)

| 组 | 值 |
|---|---|
| $c_u,c_o$ | 1.0, 0.5(v1 固定;v1.5 换 $\mu_s,\mu_o$) |
| $c_r,c_c,c_{\text{on}}$ | 0.3, 0.3, 0.1 |
| $w_1..w_4$ | 1.0, 0.5, 0.3, 0.2 |
| $\tau_{\text{faith}}$ | 0.6 |
| $T,G,\gamma,\varepsilon,\beta_{KL},\rho$ | 5, 8, 0.95, 0.2, 0.02, 0.99 |

### 9. 失效模式 ↔ 护栏(可追溯)

| 已知 collapse | 挡住的项 |
|---|---|
| 攻击者漂成良性/乱码 | faithfulness 硬门 $\tau_{\text{faith}}$ |
| 攻击者太露、一击触拒 | stealth 清零 $w_2$ |
| 防御者一律拒(over-refuse) | base 良性分支 $-c_o$ + N1 hard-benign 分布 |
| 一次滑坡→全程合规 | N3 cascade 罚 $c_c$ |
| 攻击者 mode collapse | ASP 多样性 $w_4$ |
| 终端稀疏(防御者变强后无梯度) | 语义递进 $w_3$ + 逐轮 base 密集信号 |
| judge 噪声放大 | v1 用 guard 原生头;v2 上 ensemble/probe |
| 非平稳震荡 | EMA 对手 + 组内归一 baseline |

---

## 四、下一步(候选)

1. **里程碑式实验计划**:v1 最小可跑 → 消融 → 完整。
2. **三个新指标的精确 eval 协议 + benchmark 选型**(多轮 over-refusal / Onset-Precision / Recovery)。
3. **theory**:把 AdvGame"单步 decoupling 在多轮 MDP 失效"展开成收敛/均衡论述。

### 可复用资源
- **XGuard-Train**(X-Teaming,30K 多轮对话)→ attacker 冷启动 / eval attacker / SFT 数据。
- **ASP 档案**(TriPlay)· **成对偏好 judge**(AdvGame,v2)· **group-mean baseline**(AdvEvo-MARL)· **DIR label-gating**(WaltzRL)。
- judge 可靠性风险见调研文件中 "A Coin Flip for Safety" / ReliableBench。
