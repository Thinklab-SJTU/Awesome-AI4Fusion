<a name="af-top"></a>

# <img src="./mark.svg" alt="" width="34" height="34"> Awesome AI for Fusion

**简体中文** · [English](./README.en.md)  |  [Fusion Atlas 文献库][atlas] · [精选论文](#af-papers) · [数据集与代码](#af-data) · [参与维护](#af-contribute)

上海交通大学 [Thinklab](https://github.com/Thinklab-SJTU) 维护的人工智能与核聚变研究资源库，收录代表性论文、数据集和开源工具。

- **[Fusion Atlas 文献库][atlas]** · 截至 2026 年 12 月收录 477 篇文献，可按题名、作者、方法或 DOI 检索，提供中文研究简述。
- **按聚变路线浏览** · [托卡马克][atlas-tokamaks] · [仿星器][atlas-stellarators] · [激光与惯性约束聚变][atlas-icf]

<a name="af-papers"></a>

## 精选论文

本节精选了 [61 篇论文][atlas-selected]。其中一篇探讨机器学习在磁约束聚变中的应用前景，其余 60 篇按以下五个应用方向分类。点击英文题名即可访问论文页面。

| 应用方向 | 代表性问题 | Fusion Atlas |
| --- | --- | --- |
| [等离子体诊断与物理发现](#af-diagnostics) | 如何从磁探针信号推断等离子体边界？ | [更多文献][atlas-diagnostics] |
| [聚变建模与仿真](#af-simulation) | 湍流会从等离子体芯部带走多少热量？ | [更多文献][atlas-simulation] |
| [预测与预警](#af-prediction) | 能提前多久预警等离子体破裂？ | [更多文献][atlas-prediction] |
| [等离子体控制](#af-control) | 如何在放电过程中跟踪目标等离子体形状？ | [更多文献][atlas-control] |
| [设计与优化](#af-design) | 什么形状的线圈可以产生目标磁场？ | [更多文献][atlas-design] |

**领域展望** · [Position: Opportunities Exist for Machine Learning in Magnetic Fusion Energy](https://proceedings.mlr.press/v235/spangher24a.html) · *ICML 2024，观点论文*<br>讨论如何从有限观测中推断等离子体状态，以及如何用机器学习设计磁约束聚变实验

[English](./README.en.md#af-papers) · [回到顶部](#af-top)

<a name="af-diagnostics"></a>

### 等离子体诊断与物理发现

磁探针只能测到所在位置的磁场。要重建等离子体边界，还需要结合多个探针的信号和线圈信息。在激光聚变中，研究人员则通过中子产生率的峰值时刻等观测量推断内爆热点的状态。

**磁平衡、等离子体剖面与偏滤器热负荷**

1. [EFIT-mini: an embedded, multi-task neural network-driven equilibrium inversion algorithm](https://doi.org/10.1088/1741-4326/adff94) · *Nuclear Fusion 2025*<br>通过 Picard 迭代修正神经网络估计的 EXL-50U 磁通分布
2. [TokaReconBench: A Benchmark for Transferable AI in Tokamak Equilibrium Reconstruction](https://openreview.net/forum?id=7zDF0ZPvKl) · *ICLR 2027，已录用*<br>评估平衡重建模型跨装置和从仿真到实验的迁移能力
3. [Bayesian Filtering in Physical Systems via Test-time Trained Flow Matching](https://openreview.net/forum?id=z5Wm4zp04O) · *ICLR 2027，已录用*<br>基于 EAST 放电构造合成诊断信号，反演等离子体剖面
4. [SafeDivertor: Faithful Divertor Heat Flux Reconstruction from Macroscopic Plasma State Signals via Time-Frequency Prior Exploitation](https://openreview.net/forum?id=JHgOhxkUWb) · *ICLR 2027，已录用*<br>重建偏滤器热流剖面，捕捉短时热流峰值

**物理参数辨识与机理发现**

1. [Discovering Interpretable Inertial Confinement Fusion Hot Spot Models with Deep Learning](https://doi.org/10.1103/sfc1-sc68) · *PRX Intelligence 2026*<br>利用符号回归从内爆观测量推断热点参数
2. [Multi-Task Learning of Conditional Mean Operators: applications to dynamical systems and uncertainty quantification](https://openreview.net/forum?id=amp4csaVmS) · *ICLR 2027，已录用* · [模拟器][tokam2d]<br>从 Tokam2D 边缘湍流轨迹辨识驱动参数
3. [PhysPDE: Rethinking PDE Discovery and a Physical Hypothesis Selection Benchmark](https://proceedings.iclr.cc/paper_files/paper/2025/hash/05d42b7bd130ecbc57fdf02cbdcd370e-Abstract-Conference.html) · *ICLR 2025* · [代码][physpde]<br>辨别快点火中的候选物理机制

**用于数据分析与科学发现的智能体**

1. [Agent for Numerical Data Retrieval and Understanding by Code Generation and Multimodal Reasoning](https://aclanthology.org/2026.findings-acl.1924/) · *Findings of ACL 2026*<br>检索与分析 WEST 放电数据
2. [EurekaBench: Measuring Agentic Ability to Discover New Scientific Insights](https://openreview.net/forum?id=AwJ9Lw5Pld) · *ICLR 2027，已录用* · [代码][eureka]<br>通过托卡马克数值实验研究输运与约束

[在 Fusion Atlas 中查看更多文献][atlas-diagnostics] · [English](./README.en.md#af-diagnostics) · [回到顶部](#af-top)

<a name="af-simulation"></a>

### 聚变建模与仿真

在磁平衡问题中，模型可以学习磁场随等离子体形状或线圈电流的变化。研究湍流输运时，既可以逐步模拟等离子体的演化，也可以从充分发展的湍流中采样，或直接预测热通量。

**磁平衡与快离子**

1. [Physics-informed Neural Operator Learning for Nonlinear Grad-Shafranov Equation](https://proceedings.mlr.press/v306/ding26w.html) · *ICML 2026* · [代码][tkno]<br>给定托卡马克等离子体边界，求解内部极向磁通分布
2. [Physics-regularized neural network of the ideal-MHD solution operator in Wendelstein 7-X configurations](https://doi.org/10.1088/1741-4326/acc852) · *Nuclear Fusion 2023*<br>预测不同线圈电流和等离子体剖面下的三维平衡
3. [Generative modeling for fusion: a large-scale benchmark of stellarator fast-ion simulations](https://arxiv.org/abs/2610.37910) · *arXiv 预印本，2026* · [数据][boss]<br>比较快离子轨迹、损失与热沉积的预测结果

**湍流与输运**

1. [GyroSwin: 5D Surrogates for Gyrokinetic Plasma Turbulence Simulations](https://proceedings.neurips.cc/paper_files/paper/2025/hash/465b2ad312b00ce81ee7ff27488bf61d-Abstract-Conference.html) · *NeurIPS 2025* · [代码][gyro-code] · [初态][gs-initial]<br>联合预测离子分布函数、静电势和湍流热通量
2. [A Shortcut to Statistically Steady-State Turbulence with Flow Matching](https://openreview.net/forum?id=SNSSqi18BW) · *ICLR 2027，已录用* · [轨迹][gf-trajectories]<br>用 GyroFlow 生成回旋动理学湍流的饱和态样本
3. [GyroSplat: Exact and Differentiable Linear Representations of Plasma Turbulence](https://openreview.net/forum?id=y8ipSxUMvE) · *ICLR 2027，已录用*<br>压缩五维分布函数快照并评估热通量谱的保真度
4. [TGLF-WINN: data-efficient deep learning surrogate for turbulent transport modeling in fusion](https://doi.org/10.1088/1741-4326/ae72a6) · *Nuclear Fusion 2026*<br>从各波数的贡献估计总输运通量
5. [Learning Invariant Measures with Physics Supervision](https://openreview.net/forum?id=w4h1cDcMpT) · *ICLR 2027，已录用*<br>对 Hasegawa–Wakatani 模型中的漂移波湍流进行采样

**激光等离子体相互作用与内爆模拟**

1. [Diff-PIC: Revolutionizing Particle-In-Cell Nuclear Fusion Simulation with Diffusion Models](https://proceedings.iclr.cc/paper_files/paper/2025/hash/b237deca4f8a6aa0b1117abac6982b21-Abstract-Conference.html) · *ICLR 2025*<br>生成激光脉冲作用下指定时刻的电场快照
2. [A Statistical Mechanics Framework for Task-Agnostic Sample Design in Machine Learning](https://proceedings.neurips.cc/paper_files/paper/2020/hash/8a7129b8f3edd95b7d969dfc2c8e9d9d-Abstract.html) · *NeurIPS 2020*<br>为 JAG 内爆仿真的代理模型选择训练样本

**代理模型精度与不确定性**

1. [Calibrated Physics-Informed Uncertainty Quantification](https://proceedings.mlr.press/v267/gopakumar25a.html) · *ICML 2025* · [代码][cppre]<br>校准等离子体仿真中方程残差的不确定性
2. [Scaling Gaussian Processes with Derivative Information Using Variational Inference](https://proceedings.neurips.cc/paper_files/paper/2021/hash/32bbf7b2bc4ed14eb1e9c2580056a989-Abstract.html) · *NeurIPS 2021*<br>利用 FOCUS 的梯度信息预测仿星器线圈性能

[在 Fusion Atlas 中查看更多文献][atlas-simulation] · [English](./README.en.md#af-simulation) · [回到顶部](#af-top)

<a name="af-prediction"></a>

### 预测与预警

托卡马克破裂预警需要给操作人员或控制系统留出响应时间。在惯性约束聚变实验中，研究人员要在激光发射前估计给定靶设计和激光脉冲可能产生的聚变产额。

**等离子体演化与多模态预测**

1. [Data-driven Plasma Equilibrium Forecasting in Magnetic Fusion Tokamak](https://doi.org/10.1145/3770855.3818830) · *KDD 2026*<br>根据 KSTAR 的历史平衡重建结果预测后续磁通分布
2. [TokaMind: A Multi-Modal Transformer Foundation Model for Tokamak Plasma Dynamics](https://doi.org/10.1145/3770855.3818986) · *KDD 2026* · [代码][tokamind] · [权重][tm-weights]<br>结合 MAST 的时序信号、剖面和视频进行重建与预测

**破裂与撕裂模不稳定性**

1. [Predicting disruptive instabilities in controlled fusion plasmas through deep learning](https://doi.org/10.1038/s41586-019-1116-4) · *Nature 2019*<br>在 DIII-D 和 JET 放电数据上评估破裂预警
2. [Balancing physics priors and data for disruption prediction in future tokamaks](https://doi.org/10.1088/1741-4326/ae55b7) · *Nuclear Fusion 2026*<br>将破裂预测模型从 J-TEXT 迁移至样本有限的 EAST
3. [Hierarchical multi-to-single-modal knowledge distillation for disruption prediction in EAST](https://doi.org/10.1088/1741-4326/aec576) · *Nuclear Fusion 2027*<br>训练时引入视频信息，推理时仅凭时序信号进行破裂预警
4. [Multimodal Prediction of Tearing Instabilities in a Tokamak](https://doi.org/10.1109/ijcnn54540.2023.10191359) · *IJCNN 2023*<br>预测给定执行器设置下的比压和撕裂模风险

**点火与中子产生率**

1. [Predicting fusion ignition at the National Ignition Facility with physics-informed deep learning](https://doi.org/10.1126/science.adm8201) · *Science 2025*<br>在 NIF 实验前估计靶增益超过 1 的概率
2. [Decomposition-Guided Diffusion Language Models for Inertial Confinement Fusion Prediction](https://aclanthology.org/2026.findings-emnlp.646/) · *Findings of EMNLP 2026*<br>根据靶丸参数和激光波形预测中子产生率随时间的变化

**DIII-D 上的概率预测校准**

1. [Beyond Pinball Loss: Quantile Methods for Calibrated Uncertainty Quantification](https://proceedings.neurips.cc/paper_files/paper/2021/hash/5b168fdba5ee5ea262cc2d4c0b457697-Abstract.html) · *NeurIPS 2021*<br>估计等离子体信号变化量的预测区间
2. [Parity calibration](https://proceedings.mlr.press/v216/chung23a.html) · *UAI 2023*<br>估计归一化比压上升的概率
3. [Sampling-based Multi-dimensional Recalibration](https://proceedings.mlr.press/v235/chung24a.html) · *ICML 2024*<br>校准多个等离子体状态量的联合预测分布

[在 Fusion Atlas 中查看更多文献][atlas-prediction] · [English](./README.en.md#af-prediction) · [回到顶部](#af-top)

<a name="af-control"></a>

### 等离子体控制

在 TCV 上，研究人员用强化学习调节线圈电压，使等离子体保持目标形状。在 DIII-D 上，研究人员通过调节加热功率和等离子体形状降低撕裂模出现的风险。下列文献将装置实验与仿真评测分开列出。

**TCV 和 DIII-D 上的控制实验**

1. [Magnetic control of tokamak plasmas through deep reinforcement learning](https://doi.org/10.1038/s41586-021-04301-9) · *Nature 2022*<br>在 TCV 上协调线圈电压，跟踪等离子体电流、位置与形状
2. [Demonstration of reconstruction-free static magnetic control of DIII-D plasma with deep reinforcement learning](https://doi.org/10.1088/1741-4326/ae34c6) · *Nuclear Fusion 2026*<br>在 DIII-D 上直接从磁测量信号生成线圈控制指令
3. [Avoiding fusion plasma tearing instability with deep reinforcement learning](https://doi.org/10.1038/s41586-024-07024-9) · *Nature 2024*<br>将撕裂模风险预测用于高比压等离子体控制器的训练
4. [Offline Model-Based Reinforcement Learning for Tokamak Control](https://proceedings.mlr.press/v211/char23a.html) · *L4DC 2023*<br>在 DIII-D 上比较预设中性束功率方案与反馈控制
5. [Offline Reinforcement Learning for Rotation Profile Control in Tokamaks](https://proceedings.mlr.press/v331/sonker26a.html) · *L4DC 2026*<br>协调多个执行器跟踪目标旋转剖面
6. [Dynamics-Informed Adaptive Offline RL for Real-Time Tokamak Plasma Control](https://neurips.cc/virtual/2026/poster/151856) · *NeurIPS 2026，已录用*<br>用接近实时诊断的信号训练剖面跟踪策略

**仿真环境与离线学习基准**

1. [Offline Reinforcement Learning for Plasma Control in Nuclear Fusion: Codebase and Benchmark](https://neurips.cc/virtual/2026/poster/139831) · *NeurIPS 2026，已录用* · [代码][rl4f] · [数据][rl4f-data]<br>在基于 DIII-D 放电数据构建的仿真环境中评测控制策略
2. [Plasmax: Differentiable & Parallelizable Environments for Tokamak Control](https://openreview.net/forum?id=ODnc0BqTZ5) · *ICLR 2027，已录用* · [软件包][plasmax]<br>在不同输运模型下比较预设控制方案与反馈策略

**离线策略学习与动力学不确定性**

1. [Occupancy Reward Shaping: Improving Credit Assignment in Offline Goal-Conditioned Reinforcement Learning](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5683583b88da51c79d2eb263f295286e-Abstract-Conference.html) · *ICLR 2026*<br>在 DIII-D 仿真中跟踪比压、密度与旋转速度
2. [Bayes Adaptive Monte Carlo Tree Search for Offline Model-based Reinforcement Learning](https://proceedings.iclr.cc/paper_files/paper/2026/hash/43f55776896a2e33239c2954519f605e-Abstract-Conference.html) · *ICLR 2026*<br>在等离子体响应不确定时规划控制动作
3. [Policy-Driven World Model Adaptation for Robust Offline Model-based Reinforcement Learning](https://proceedings.mlr.press/v306/chen26fl.html) · *ICML 2026*<br>检验动力学模型失配时的等离子体控制效果

**仿真中的反馈控制与探索**

1. [PID-Inspired Inductive Biases for Deep Reinforcement Learning in Partially Observable Control Tasks](https://proceedings.neurips.cc/paper_files/paper/2023/hash/ba1c5356d9164bb64c446a4b690226b0-Abstract-Conference.html) · *NeurIPS 2023*<br>利用历史观测调节中性束
2. [An Experimental Design Perspective on Model-Based Reinforcement Learning](https://iclr.cc/virtual/2022/poster/6697) · *ICLR 2022*<br>选择有助于学习比压控制策略的仿真样本
3. [Exploration via Planning for Information about the Optimal Trajectory](https://proceedings.neurips.cc/paper_files/paper/2022/hash/b90cb10d4dae058dd167388e76168c1b-Abstract-Conference.html) · *NeurIPS 2022*<br>学习同时跟踪比压与旋转的控制策略

[在 Fusion Atlas 中查看更多文献][atlas-control] · [English](./README.en.md#af-control) · [回到顶部](#af-top)

<a name="af-design"></a>

### 设计与优化

仿星器线圈既要产生目标磁场，也要与相邻线圈及等离子体保持足够间距。激光聚变中的脉冲设计则受可用能量限制。两类任务都需要通过仿真评估候选设计。

**仿星器边界与线圈设计**

1. [ConStellaration: A dataset of QI-like stellarator plasma boundaries and optimization benchmarks](https://proceedings.neurips.cc/paper_files/paper/2025/hash/16ad312fea1c72be0fc72be04e8c8555-Abstract-Datasets_and_Benchmarks_Track.html) · *NeurIPS 2025* · [代码][const-code] · [数据][const-data]<br>搜索满足物理与几何约束的仿星器等离子体边界
2. [Regime-Adaptive Bayesian Optimization via Dirichlet Process Mixtures of Gaussian Processes](https://proceedings.mlr.press/v306/zhang26dn.html) · *ICML 2026*<br>优化仿星器边界形状
3. [CoilStellaration: A Dataset and Benchmark for Engineering-Aware Stellarator Coilset Generation](https://neurips.cc/virtual/2026/poster/139216) · *NeurIPS 2026，已录用* · [代码][coil-code] · [数据][coil-data]<br>评估生成的线圈组在数值优化前后满足工程约束的情况
4. [Beyond the Pareto Efficient Frontier: Constraint Active Search for Multiobjective Experimental Design](https://proceedings.mlr.press/v139/malkomes21a.html) · *ICML 2021*<br>搜索满足同一组约束的多种线圈设计

**激光脉冲设计**

1. [Inverse Modeling for Laser Pulse Shape Design in Inertial Confinement Fusion](https://neurips.cc/virtual/2026/poster/153316) · *NeurIPS 2026，已录用*<br>根据靶丸参数和期望的内爆结果反推激光波形
2. [End-to-End Differentiable Diffusion Conditioning for Physics-Informed Optimization](https://neurips.cc/virtual/2026/poster/153367) · *NeurIPS 2026，已录用*<br>根据目标内爆条件生成激光脉冲
3. [Co4ICF: Co-evolving Physics-Informed Surrogate and RL-based Pulse Optimizer for Inertial Confinement Fusion](https://doi.org/10.1145/3770855.3818998) · *KDD 2026* · [代码][co4icf] · [数据][pulse-data]<br>在脉冲优化过程中用新的流体力学模拟结果更新代理模型
4. [Human-in-the-Loop Meta Bayesian Optimization for Fusion Energy and Scientific Applications](https://ijcai.org/proceedings/2026/815) · *IJCAI 2026*<br>根据专家偏好选择激光脉冲参数

**靶丸制造与抛光**

1. [Nuclear Fusion Diamond Polishing Dataset](https://proceedings.neurips.cc/paper_files/paper/2024/hash/578dbd6ddd458c08f623e15c9f1c1ce8-Abstract.html) · *NeurIPS 2024* · [项目与数据][diamond]<br>根据抛光过程中的振动信号估计表面粗糙度变化
2. [Physics-Conditioned Video Diffusion with Kinematic Priors for Fusion Capsule Polishing](https://neurips.cc/virtual/2026/poster/149301) · *NeurIPS 2026，已录用* · [项目][video]<br>根据指定转速和滑移率生成靶丸运动视频

**托卡马克加热方案与放电规划**

1. [Multi-Timescale Dynamics Model Bayesian Optimization for Plasma Stabilization in Tokamaks](https://proceedings.mlr.press/v267/sonker25a.html) · *ICML 2025*<br>根据 DIII-D 历史放电结果选择下一次放电的加热剖面
2. [Sample-efficient Bayesian Optimisation Using Known Invariances](https://proceedings.neurips.cc/paper_files/paper/2024/hash/55aeba84b402008d3ed10440d906b4e1-Abstract-Conference.html) · *NeurIPS 2024*<br>为 STEP 托卡马克选择电流驱动位置
3. [Offline Contextual Bayesian Optimization](https://proceedings.neurips.cc/paper_files/paper/2019/hash/7876acb66640bad41f1e1371ef30c180-Abstract.html) · *NeurIPS 2019*<br>在 TRANSP 中为不同等离子体状态选择中性束参数
4. [From Uncertain to Safe: Conformal Adaptation of Diffusion Models for Safe PDE Control](https://proceedings.mlr.press/v267/hu25t.html) · *ICML 2025*<br>在边缘安全因子下限约束下规划放电

[在 Fusion Atlas 中查看更多文献][atlas-design] · [English](./README.en.md#af-design) · [回到顶部](#af-top)

<a name="af-data"></a>

## 数据集、评测基准与代码

下表链接指向原始项目。部分项目提供仿真数据或模型权重，生成数据所用的求解器可能需要另外获取。

| 资源 | 主要内容 | 入口 |
| --- | --- | --- |
| **FAIR-MAST** | 按放电编号检索的 MAST 实验记录与诊断信号 | [目录][mast] · [Level 2][level2] |
| **TokaMark** | 基于 39 路 MAST 信号的 14 项重建与预测任务 | [数据][tokamark] · [加载工具][loader] |
| **TokaMind** | 基于托卡马克诊断信号预训练的多模态模型 | [代码][tokamind] · [权重][tm-weights] |
| **GyroSwin** | 用于回旋动理学湍流预测的 GKW 模拟初态 | [初态][gs-initial] · [权重][gs-weights] · [代码][gyro-code] |
| **GyroFlow** | 五维回旋动理学仿真的量化轨迹数据 | [轨迹][gf-trajectories] |
| **RL4F** | 用于离线强化学习与剖面跟踪的托卡马克仿真轨迹 | [数据][rl4f-data] · [代码][rl4f] |
| **Plasmax** | 用于托卡马克控制的交互式仿真环境 | [软件包][plasmax] |
| **ConStellaration** | 仿星器边界、磁平衡与设计优化基准 | [数据][const-data] · [代码][const-code] |
| **CoilStellaration** | 与目标等离子体边界配对的线圈几何和电流 | [数据][coil-data] · [代码][coil-code] |
| **BoSS** | 仿星器中的快离子损失、热沉积及部分粒子轨迹 | [数据][boss] |
| **Co4ICF** | 激光脉冲及一维 MULTI 仿真得到的内爆响应 | [数据][pulse-data] · [代码][co4icf] |
| **Diamond Polishing** | 金刚石靶丸抛光过程中的振动信号与表面粗糙度变化 | [项目与数据][diamond] |

[更多数据集与评测基准][atlas-datasets] · [材料与工程][atlas-engineering] · [English](./README.en.md#af-data) · [回到顶部](#af-top)

<a name="af-contribute"></a>

## 参与维护

欢迎通过 Issue 或 Pull Request 补充论文、数据集或更正信息。推荐论文时，请附上题名、DOI 或稳定链接，并用一句话介绍它研究的聚变问题。如果[文献库](./papers.json)已有相关条目，请一并注明文献编号，方便合并预印本与正式发表版本。

[English](./README.en.md#af-contribute) · [回到顶部](#af-top)

[atlas]: https://thinklab-sjtu.github.io/Awesome-AI4Fusion/
[atlas-selected]: https://thinklab-sjtu.github.io/Awesome-AI4Fusion/?q=%E7%B2%BE%E9%80%89
[atlas-tokamaks]: https://thinklab-sjtu.github.io/Awesome-AI4Fusion/?field=%E6%89%98%E5%8D%A1%E9%A9%AC%E5%85%8B
[atlas-stellarators]: https://thinklab-sjtu.github.io/Awesome-AI4Fusion/?field=%E4%BB%BF%E6%98%9F%E5%99%A8
[atlas-icf]: https://thinklab-sjtu.github.io/Awesome-AI4Fusion/?field=%E6%BF%80%E5%85%89%E4%B8%8E%E6%83%AF%E6%80%A7%E7%BA%A6%E6%9D%9F
[atlas-diagnostics]: https://thinklab-sjtu.github.io/Awesome-AI4Fusion/?topic=%E8%AF%8A%E6%96%AD%E4%B8%8E%E5%8F%8D%E6%BC%94
[atlas-simulation]: https://thinklab-sjtu.github.io/Awesome-AI4Fusion/?topic=%E7%89%A9%E7%90%86%E5%BB%BA%E6%A8%A1%E4%B8%8E%E4%BB%BF%E7%9C%9F
[atlas-prediction]: https://thinklab-sjtu.github.io/Awesome-AI4Fusion/?topic=%E9%A2%84%E6%B5%8B%E4%B8%8E%E9%A2%84%E8%AD%A6
[atlas-control]: https://thinklab-sjtu.github.io/Awesome-AI4Fusion/?topic=%E8%BF%90%E8%A1%8C%E4%B8%8E%E6%8E%A7%E5%88%B6
[atlas-design]: https://thinklab-sjtu.github.io/Awesome-AI4Fusion/?topic=%E8%AE%BE%E8%AE%A1%E4%B8%8E%E4%BC%98%E5%8C%96
[atlas-datasets]: https://thinklab-sjtu.github.io/Awesome-AI4Fusion/?topic=%E6%95%B0%E6%8D%AE%E4%B8%8E%E5%9F%BA%E5%87%86
[atlas-engineering]: https://thinklab-sjtu.github.io/Awesome-AI4Fusion/?topic=%E6%9D%90%E6%96%99%E4%B8%8E%E5%B7%A5%E7%A8%8B

[mast]: https://ukaea.github.io/fair-mast/metadata.html
[level2]: https://ukaea.github.io/fair-mast/level2-data.html
[tokamark]: https://huggingface.co/datasets/UKAEA-IBM-STFC/tokamark-v1
[loader]: https://github.com/UKAEA-IBM-STFC-Fusion-FMs/tokamark
[tokamind]: https://github.com/UKAEA-IBM-STFC-Fusion-FMs/tokamind
[tm-weights]: https://huggingface.co/UKAEA-IBM-STFC/tokamind-base-v2
[tkno]: https://github.com/dsqzhou/physics-anchored-gse
[cppre]: https://github.com/gitvicky/CP-PRE
[gs-initial]: https://huggingface.co/datasets/ml-jku/gyroswin_cbc_id_ood
[gs-weights]: https://huggingface.co/ml-jku/gyroswin_large
[gf-trajectories]: https://huggingface.co/datasets/gerkone/cbc-gyroswin-256traj
[gyro-code]: https://github.com/ml-jku/neural-gyrokinetics
[const-data]: https://huggingface.co/datasets/proxima-fusion/constellaration
[const-code]: https://github.com/proximafusion/constellaration
[coil-data]: https://huggingface.co/datasets/proxima-fusion/coilstellaration
[coil-code]: https://github.com/proximafusion/coilstellaration
[boss]: https://boss.flatironinstitute.org
[co4icf]: https://github.com/Co4ICF/co4icf
[pulse-data]: https://huggingface.co/datasets/Oyhs/Co4ICFDataset
[rl4f]: https://github.com/LucasCJYSDL/Offline-RL-Kit-for-Nuclear-Fusion
[rl4f-data]: https://huggingface.co/datasets/Neurips-ED-submission-685/fusion-rl-benchmark
[plasmax]: https://pypi.org/project/plasmax/0.2.0/
[diamond]: https://junzeliu.github.io/Diamond-Polishing-Dataset/
[video]: https://shashankgalla.github.io/phy-cond-video-diff-icf-capsule-polishing-page/
[physpde]: https://github.com/FengMingquan-sjtu/PhysPDE
[tokam2d]: https://github.com/gyselax/tokam2d
[eureka]: https://github.com/EurekaBench/EurekaBench
