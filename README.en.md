<a name="af-top"></a>

# <img src="./mark.svg" alt="" width="34" height="34"> Awesome AI for Fusion

[简体中文](./README.md) · **English**  |  [Fusion Atlas][atlas] · [Papers](#af-papers) · [Datasets & code](#af-data) · [Contribute](#af-contribute)

A curated collection of papers, datasets and software on AI for fusion energy, maintained by [Thinklab](https://github.com/Thinklab-SJTU) at Shanghai Jiao Tong University.

- **[Fusion Atlas][atlas]** · The December 2026 collection includes 477 records searchable by title, author, method or DOI. The interface and summaries are in Chinese.
- **Browse by approach** · [Tokamaks][atlas-tokamaks] · [Stellarators][atlas-stellarators] · [Laser and inertial confinement fusion][atlas-icf]

<a name="af-papers"></a>

## Selected papers

Of the [61 selected papers][atlas-selected], one explores opportunities for machine learning in magnetic fusion. The other 60 are grouped into the five application areas below. Each title links to the paper.

| Application | Example question | Fusion Atlas |
| --- | --- | --- |
| [Plasma diagnostics and physical discovery](#af-diagnostics) | What can magnetic probes tell us about the plasma boundary? | [Browse][atlas-diagnostics] |
| [Fusion modeling and simulation](#af-simulation) | How much heat does plasma turbulence carry out of the core? | [Browse][atlas-simulation] |
| [Prediction and early warning](#af-prediction) | How far in advance can we predict a disruption? | [Browse][atlas-prediction] |
| [Plasma control](#af-control) | How can a controller track a target plasma shape during a discharge? | [Browse][atlas-control] |
| [Design and optimization](#af-design) | Which coil shapes can produce the target magnetic field? | [Browse][atlas-design] |

**Perspective** · [Position: Opportunities Exist for Machine Learning in Magnetic Fusion Energy](https://proceedings.mlr.press/v235/spangher24a.html) · *ICML 2024, Position Paper*<br>A perspective on learning from partial observations and designing magnetic fusion experiments

[简体中文](./README.md#af-papers) · [Back to top](#af-top)

<a name="af-diagnostics"></a>

### Plasma diagnostics and physical discovery

A magnetic probe measures the field at one point. Reconstructing the plasma boundary requires combining signals from many probes with information about the coils. In laser fusion, researchers use observables such as the time of peak neutron production to infer conditions inside an imploding capsule.

**Equilibrium, plasma profiles and divertor heat loads**

1. [EFIT-mini: an embedded, multi-task neural network-driven equilibrium inversion algorithm](https://doi.org/10.1088/1741-4326/adff94) · *Nuclear Fusion 2025*<br>Refining a neural estimate of the EXL-50U flux map with Picard iterations
2. [TokaReconBench: A Benchmark for Transferable AI in Tokamak Equilibrium Reconstruction](https://openreview.net/forum?id=7zDF0ZPvKl) · *ICLR 2027, accepted*<br>Testing transfer across tokamaks and from simulated to measured signals
3. [Bayesian Filtering in Physical Systems via Test-time Trained Flow Matching](https://openreview.net/forum?id=z5Wm4zp04O) · *ICLR 2027, accepted*<br>Inferring plasma profiles from synthetic diagnostics based on EAST discharges
4. [SafeDivertor: Faithful Divertor Heat Flux Reconstruction from Macroscopic Plasma State Signals via Time-Frequency Prior Exploitation](https://openreview.net/forum?id=JHgOhxkUWb) · *ICLR 2027, accepted*<br>Resolving brief peaks in heat flux at the divertor

**Physical parameters and mechanisms**

1. [Discovering Interpretable Inertial Confinement Fusion Hot Spot Models with Deep Learning](https://doi.org/10.1103/sfc1-sc68) · *PRX Intelligence 2026*<br>Using symbolic regression to infer hot-spot properties from implosion observables
2. [Multi-Task Learning of Conditional Mean Operators: applications to dynamical systems and uncertainty quantification](https://openreview.net/forum?id=amp4csaVmS) · *ICLR 2027, accepted* · [Simulator][tokam2d]<br>Inferring the parameters that drive edge turbulence in Tokam2D
3. [PhysPDE: Rethinking PDE Discovery and a Physical Hypothesis Selection Benchmark](https://proceedings.iclr.cc/paper_files/paper/2025/hash/05d42b7bd130ecbc57fdf02cbdcd370e-Abstract-Conference.html) · *ICLR 2025* · [Code][physpde]<br>Distinguishing physical mechanisms in fast ignition

**AI agents for data analysis and discovery**

1. [Agent for Numerical Data Retrieval and Understanding by Code Generation and Multimodal Reasoning](https://aclanthology.org/2026.findings-acl.1924/) · *Findings of ACL 2026*<br>Retrieving and analyzing WEST discharge data
2. [EurekaBench: Measuring Agentic Ability to Discover New Scientific Insights](https://openreview.net/forum?id=AwJ9Lw5Pld) · *ICLR 2027, accepted* · [Code][eureka]<br>Investigating transport and confinement in tokamak simulations

[More papers in Fusion Atlas][atlas-diagnostics] · [简体中文](./README.md#af-diagnostics) · [Back to top](#af-top)

<a name="af-simulation"></a>

### Fusion modeling and simulation

For magnetic equilibrium, a model can learn how the field depends on the shape of the plasma and the currents in the coils. For turbulent transport, researchers can follow the evolving plasma, sample states from fully developed turbulence or predict heat flux directly.

**Magnetic equilibrium and fast ions**

1. [Physics-informed Neural Operator Learning for Nonlinear Grad-Shafranov Equation](https://proceedings.mlr.press/v306/ding26w.html) · *ICML 2026* · [Code][tkno]<br>Solving for poloidal flux inside a prescribed tokamak boundary
2. [Physics-regularized neural network of the ideal-MHD solution operator in Wendelstein 7-X configurations](https://doi.org/10.1088/1741-4326/acc852) · *Nuclear Fusion 2023*<br>Learning three-dimensional equilibria as coil currents and plasma profiles vary
3. [Generative modeling for fusion: a large-scale benchmark of stellarator fast-ion simulations](https://arxiv.org/abs/2610.37910) · *arXiv preprint, 2026* · [Data][boss]<br>Comparing predictions of fast-ion trajectories, losses and heat deposition

**Turbulence and transport**

1. [GyroSwin: 5D Surrogates for Gyrokinetic Plasma Turbulence Simulations](https://proceedings.neurips.cc/paper_files/paper/2025/hash/465b2ad312b00ce81ee7ff27488bf61d-Abstract-Conference.html) · *NeurIPS 2025* · [Code][gyro-code] · [Initial states][gs-initial]<br>Predicting the ion distribution, electrostatic potential and turbulent heat flux together
2. [A Shortcut to Statistically Steady-State Turbulence with Flow Matching](https://openreview.net/forum?id=SNSSqi18BW) · *ICLR 2027, accepted* · [Trajectories][gf-trajectories]<br>Sampling saturated gyrokinetic turbulence with GyroFlow
3. [GyroSplat: Exact and Differentiable Linear Representations of Plasma Turbulence](https://openreview.net/forum?id=y8ipSxUMvE) · *ICLR 2027, accepted*<br>Testing how well compressed five-dimensional snapshots preserve heat flux spectra
4. [TGLF-WINN: data-efficient deep learning surrogate for turbulent transport modeling in fusion](https://doi.org/10.1088/1741-4326/ae72a6) · *Nuclear Fusion 2026*<br>Estimating total transport fluxes from contributions at individual wavenumbers
5. [Learning Invariant Measures with Physics Supervision](https://openreview.net/forum?id=w4h1cDcMpT) · *ICLR 2027, accepted*<br>Sampling drift-wave turbulence in the Hasegawa–Wakatani model

**Laser–plasma interactions and implosions**

1. [Diff-PIC: Revolutionizing Particle-In-Cell Nuclear Fusion Simulation with Diffusion Models](https://proceedings.iclr.cc/paper_files/paper/2025/hash/b237deca4f8a6aa0b1117abac6982b21-Abstract-Conference.html) · *ICLR 2025*<br>Generating electric field snapshots at a chosen time during a laser pulse
2. [A Statistical Mechanics Framework for Task-Agnostic Sample Design in Machine Learning](https://proceedings.neurips.cc/paper_files/paper/2020/hash/8a7129b8f3edd95b7d969dfc2c8e9d9d-Abstract.html) · *NeurIPS 2020*<br>Selecting JAG implosion simulations to train a surrogate

**Surrogate accuracy and uncertainty**

1. [Calibrated Physics-Informed Uncertainty Quantification](https://proceedings.mlr.press/v267/gopakumar25a.html) · *ICML 2025* · [Code][cppre]<br>Calibrating uncertainty in equation residuals for plasma simulations
2. [Scaling Gaussian Processes with Derivative Information Using Variational Inference](https://proceedings.neurips.cc/paper_files/paper/2021/hash/32bbf7b2bc4ed14eb1e9c2580056a989-Abstract.html) · *NeurIPS 2021*<br>Using FOCUS gradients to predict stellarator coil quality

[More papers in Fusion Atlas][atlas-simulation] · [简体中文](./README.md#af-simulation) · [Back to top](#af-top)

<a name="af-prediction"></a>

### Prediction and early warning

A disruption warning is useful only if it leaves time to act. In an inertial confinement fusion (ICF) experiment, researchers estimate the likely yield of a proposed target and laser pulse before the shot.

**Plasma evolution and multimodal forecasting**

1. [Data-driven Plasma Equilibrium Forecasting in Magnetic Fusion Tokamak](https://doi.org/10.1145/3770855.3818830) · *KDD 2026*<br>Forecasting magnetic flux maps from earlier KSTAR reconstructions
2. [TokaMind: A Multi-Modal Transformer Foundation Model for Tokamak Plasma Dynamics](https://doi.org/10.1145/3770855.3818986) · *KDD 2026* · [Code][tokamind] · [Weights][tm-weights]<br>Combining MAST time series, profiles and video for reconstruction and forecasting

**Disruptions and tearing instabilities**

1. [Predicting disruptive instabilities in controlled fusion plasmas through deep learning](https://doi.org/10.1038/s41586-019-1116-4) · *Nature 2019*<br>Testing disruption warnings on DIII-D and JET discharges
2. [Balancing physics priors and data for disruption prediction in future tokamaks](https://doi.org/10.1088/1741-4326/ae55b7) · *Nuclear Fusion 2026*<br>Transferring disruption predictors from J-TEXT to EAST with limited target data
3. [Hierarchical multi-to-single-modal knowledge distillation for disruption prediction in EAST](https://doi.org/10.1088/1741-4326/aec576) · *Nuclear Fusion 2027*<br>Training with video and time series, then predicting disruptions from time series alone
4. [Multimodal Prediction of Tearing Instabilities in a Tokamak](https://doi.org/10.1109/ijcnn54540.2023.10191359) · *IJCNN 2023*<br>Forecasting pressure and tearing susceptibility under proposed actuator settings

**Ignition and neutron production**

1. [Predicting fusion ignition at the National Ignition Facility with physics-informed deep learning](https://doi.org/10.1126/science.adm8201) · *Science 2025*<br>Predicting the probability of target gain above unity for a planned NIF shot
2. [Decomposition-Guided Diffusion Language Models for Inertial Confinement Fusion Prediction](https://aclanthology.org/2026.findings-emnlp.646/) · *Findings of EMNLP 2026*<br>Predicting the neutron production history from capsule parameters and a laser waveform

**Calibrating forecasts on DIII-D**

1. [Beyond Pinball Loss: Quantile Methods for Calibrated Uncertainty Quantification](https://proceedings.neurips.cc/paper_files/paper/2021/hash/5b168fdba5ee5ea262cc2d4c0b457697-Abstract.html) · *NeurIPS 2021*<br>Estimating prediction intervals for changes in plasma signals
2. [Parity calibration](https://proceedings.mlr.press/v216/chung23a.html) · *UAI 2023*<br>Estimating the probability of a rise in normalized beta
3. [Sampling-based Multi-dimensional Recalibration](https://proceedings.mlr.press/v235/chung24a.html) · *ICML 2024*<br>Calibrating the joint predictive distribution of several plasma variables

[More papers in Fusion Atlas][atlas-prediction] · [简体中文](./README.md#af-prediction) · [Back to top](#af-top)

<a name="af-control"></a>

### Plasma control

On TCV, a learned controller adjusted coil voltages to shape the plasma. On DIII-D, researchers used heating and shape control to reduce the risk of tearing instabilities. We list tokamak experiments separately from simulation studies.

**Control experiments on TCV and DIII-D**

1. [Magnetic control of tokamak plasmas through deep reinforcement learning](https://doi.org/10.1038/s41586-021-04301-9) · *Nature 2022*<br>Coordinating coil voltages on TCV to track plasma current, position and shape
2. [Demonstration of reconstruction-free static magnetic control of DIII-D plasma with deep reinforcement learning](https://doi.org/10.1088/1741-4326/ae34c6) · *Nuclear Fusion 2026*<br>Mapping magnetic measurements directly to coil commands on DIII-D
3. [Avoiding fusion plasma tearing instability with deep reinforcement learning](https://doi.org/10.1038/s41586-024-07024-9) · *Nature 2024*<br>Using predicted tearing risk to train a controller for high-pressure plasmas
4. [Offline Model-Based Reinforcement Learning for Tokamak Control](https://proceedings.mlr.press/v211/char23a.html) · *L4DC 2023*<br>Comparing fixed neutral beam schedules with feedback control on DIII-D
5. [Offline Reinforcement Learning for Rotation Profile Control in Tokamaks](https://proceedings.mlr.press/v331/sonker26a.html) · *L4DC 2026*<br>Coordinating several actuators to track a target rotation profile
6. [Dynamics-Informed Adaptive Offline RL for Real-Time Tokamak Plasma Control](https://neurips.cc/virtual/2026/poster/151856) · *NeurIPS 2026, accepted*<br>Training policies with signals that approximate the measurements available in real time

**Simulators and offline learning benchmarks**

1. [Offline Reinforcement Learning for Plasma Control in Nuclear Fusion: Codebase and Benchmark](https://neurips.cc/virtual/2026/poster/139831) · *NeurIPS 2026, accepted* · [Code][rl4f] · [Data][rl4f-data]<br>Evaluating control policies in a simulator fitted to DIII-D discharges
2. [Plasmax: Differentiable & Parallelizable Environments for Tokamak Control](https://openreview.net/forum?id=ODnc0BqTZ5) · *ICLR 2027, accepted* · [Package][plasmax]<br>Comparing fixed schedules and feedback policies across transport models

**Learning from recorded discharges and uncertain dynamics**

1. [Occupancy Reward Shaping: Improving Credit Assignment in Offline Goal-Conditioned Reinforcement Learning](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5683583b88da51c79d2eb263f295286e-Abstract-Conference.html) · *ICLR 2026*<br>Tracking pressure, density and rotation in DIII-D simulations
2. [Bayes Adaptive Monte Carlo Tree Search for Offline Model-based Reinforcement Learning](https://proceedings.iclr.cc/paper_files/paper/2026/hash/43f55776896a2e33239c2954519f605e-Abstract-Conference.html) · *ICLR 2026*<br>Planning under uncertainty in the plasma response
3. [Policy-Driven World Model Adaptation for Robust Offline Model-based Reinforcement Learning](https://proceedings.mlr.press/v306/chen26fl.html) · *ICML 2026*<br>Testing plasma control policies under model mismatch

**Feedback and exploration in simulation**

1. [PID-Inspired Inductive Biases for Deep Reinforcement Learning in Partially Observable Control Tasks](https://proceedings.neurips.cc/paper_files/paper/2023/hash/ba1c5356d9164bb64c446a4b690226b0-Abstract-Conference.html) · *NeurIPS 2023*<br>Adjusting neutral beam power using past measurements
2. [An Experimental Design Perspective on Model-Based Reinforcement Learning](https://iclr.cc/virtual/2022/poster/6697) · *ICLR 2022*<br>Selecting informative simulations for pressure control
3. [Exploration via Planning for Information about the Optimal Trajectory](https://proceedings.neurips.cc/paper_files/paper/2022/hash/b90cb10d4dae058dd167388e76168c1b-Abstract-Conference.html) · *NeurIPS 2022*<br>Learning to track pressure and rotation together

[More papers in Fusion Atlas][atlas-control] · [简体中文](./README.md#af-control) · [Back to top](#af-top)

<a name="af-design"></a>

### Design and optimization

A stellarator coil set must produce the desired field while leaving room for adjacent coils and the plasma. In laser fusion, a proposed pulse must fit the available energy budget. Both tasks use simulations to evaluate candidate designs.

**Stellarator boundaries and coils**

1. [ConStellaration: A dataset of QI-like stellarator plasma boundaries and optimization benchmarks](https://proceedings.neurips.cc/paper_files/paper/2025/hash/16ad312fea1c72be0fc72be04e8c8555-Abstract-Datasets_and_Benchmarks_Track.html) · *NeurIPS 2025* · [Code][const-code] · [Data][const-data]<br>Searching for stellarator boundaries that meet physical and geometric constraints
2. [Regime-Adaptive Bayesian Optimization via Dirichlet Process Mixtures of Gaussian Processes](https://proceedings.mlr.press/v306/zhang26dn.html) · *ICML 2026*<br>Optimizing stellarator boundary shapes
3. [CoilStellaration: A Dataset and Benchmark for Engineering-Aware Stellarator Coilset Generation](https://neurips.cc/virtual/2026/poster/139216) · *NeurIPS 2026, accepted* · [Code][coil-code] · [Data][coil-data]<br>Checking whether proposed coils meet engineering constraints before and after optimization
4. [Beyond the Pareto Efficient Frontier: Constraint Active Search for Multiobjective Experimental Design](https://proceedings.mlr.press/v139/malkomes21a.html) · *ICML 2021*<br>Finding multiple coil designs that meet the same constraints

**Laser pulse design**

1. [Inverse Modeling for Laser Pulse Shape Design in Inertial Confinement Fusion](https://neurips.cc/virtual/2026/poster/153316) · *NeurIPS 2026, accepted*<br>Inferring laser waveforms from capsule parameters and desired implosion outcomes
2. [End-to-End Differentiable Diffusion Conditioning for Physics-Informed Optimization](https://neurips.cc/virtual/2026/poster/153367) · *NeurIPS 2026, accepted*<br>Generating pulses for target implosion conditions
3. [Co4ICF: Co-evolving Physics-Informed Surrogate and RL-based Pulse Optimizer for Inertial Confinement Fusion](https://doi.org/10.1145/3770855.3818998) · *KDD 2026* · [Code][co4icf] · [Data][pulse-data]<br>Updating a surrogate with new hydrodynamic simulations during pulse optimization
4. [Human-in-the-Loop Meta Bayesian Optimization for Fusion Energy and Scientific Applications](https://ijcai.org/proceedings/2026/815) · *IJCAI 2026*<br>Using expert preferences to select pulse parameters

**Capsule fabrication and polishing**

1. [Nuclear Fusion Diamond Polishing Dataset](https://proceedings.neurips.cc/paper_files/paper/2024/hash/578dbd6ddd458c08f623e15c9f1c1ce8-Abstract.html) · *NeurIPS 2024* · [Project & data][diamond]<br>Estimating changes in surface roughness from polishing vibrations
2. [Physics-Conditioned Video Diffusion with Kinematic Priors for Fusion Capsule Polishing](https://neurips.cc/virtual/2026/poster/149301) · *NeurIPS 2026, accepted* · [Project][video]<br>Generating videos of capsule motion at specified rotation speeds and slip ratios

**Tokamak heating and discharge planning**

1. [Multi-Timescale Dynamics Model Bayesian Optimization for Plasma Stabilization in Tokamaks](https://proceedings.mlr.press/v267/sonker25a.html) · *ICML 2025*<br>Choosing a heating profile between DIII-D discharges
2. [Sample-efficient Bayesian Optimisation Using Known Invariances](https://proceedings.neurips.cc/paper_files/paper/2024/hash/55aeba84b402008d3ed10440d906b4e1-Abstract-Conference.html) · *NeurIPS 2024*<br>Selecting current drive locations for the STEP tokamak
3. [Offline Contextual Bayesian Optimization](https://proceedings.neurips.cc/paper_files/paper/2019/hash/7876acb66640bad41f1e1371ef30c180-Abstract.html) · *NeurIPS 2019*<br>Choosing neutral beam settings across plasma states in TRANSP
4. [From Uncertain to Safe: Conformal Adaptation of Diffusion Models for Safe PDE Control](https://proceedings.mlr.press/v267/hu25t.html) · *ICML 2025*<br>Planning a discharge subject to a lower bound on the edge safety factor

[More papers in Fusion Atlas][atlas-design] · [简体中文](./README.md#af-design) · [Back to top](#af-top)

<a name="af-data"></a>

## Datasets, benchmarks and code

Links lead to the original projects. Access to simulation data or model weights may not include access to the underlying solver.

| Resource | What it covers | Access |
| --- | --- | --- |
| **FAIR-MAST** | MAST discharge records and diagnostic signals indexed by shot | [Catalog][mast] · [Level 2][level2] |
| **TokaMark** | 14 reconstruction and forecasting tasks using 39 MAST signals | [Data][tokamark] · [Loader][loader] |
| **TokaMind** | Multimodal model pretrained on tokamak diagnostics | [Code][tokamind] · [Weights][tm-weights] |
| **GyroSwin** | Initial states from GKW for predicting gyrokinetic turbulence | [Initial states][gs-initial] · [Weights][gs-weights] · [Code][gyro-code] |
| **GyroFlow** | Quantized trajectories from five-dimensional gyrokinetic simulations | [Trajectories][gf-trajectories] |
| **RL4F** | Simulated trajectories for offline reinforcement learning and profile tracking | [Data][rl4f-data] · [Code][rl4f] |
| **Plasmax** | Interactive environments for tokamak control in simulation | [Package][plasmax] |
| **ConStellaration** | Stellarator boundaries, magnetic equilibria and design benchmarks | [Data][const-data] · [Code][const-code] |
| **CoilStellaration** | Coil geometries and currents paired with target plasma boundaries | [Data][coil-data] · [Code][coil-code] |
| **BoSS** | Fast-ion losses, heat deposition and selected particle trajectories in stellarators | [Data][boss] |
| **Co4ICF** | Laser pulses and implosion responses from one-dimensional MULTI simulations | [Data][pulse-data] · [Code][co4icf] |
| **Diamond Polishing** | Vibration signals and changes in surface roughness during capsule polishing | [Project & data][diamond] |

[More datasets and benchmarks][atlas-datasets] · [Materials and engineering][atlas-engineering] · [简体中文](./README.md#af-data) · [Back to top](#af-top)

<a name="af-contribute"></a>

## Contributing

To suggest a paper or correct a record, open an issue or submit a pull request. Include the title, a DOI or stable link, and one sentence on the fusion task. If a paper is already in [the catalog](./papers.json), please include its record ID so we can link the preprint and published versions.

[简体中文](./README.md#af-contribute) · [Back to top](#af-top)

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
