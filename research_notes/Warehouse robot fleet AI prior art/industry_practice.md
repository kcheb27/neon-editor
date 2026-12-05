# Industry Practice: Warehouse Robot Fleet Task Assignment, Orchestration, and Use of ML/RL

Research note (compiled 2026-12-05). Method caveat: www.amazon.science, arxiv.org and www.symbotic.com could not be fetched from this session (blocked by network allowlist), so content for those is taken from search-result summaries rather than full-text reads. Nearly all performance figures below are **vendor claims**, not independently verified.

## How is task assignment done in production (rules, optimization, ML)? Centralized vs decentralized?

### Takeaway
Every major goods-to-person / grid / AMR vendor publicly describes a **centralized fleet "brain"** that does task assignment plus routing/traffic management with fast rolling replanning (AutoStore: every second; Symbotic: ~every 5 s; Ocado: 10 messages/s per bot). The core is described as proprietary optimization/search algorithms; ML/RL appears mostly as an add-on layer (prediction of arrival/congestion, priority decisions, navigation, demand forecasting) rather than as an end-to-end learned dispatcher. Decentralized/negotiation-based coordination appears mainly in the open-source, multi-vendor Open-RMF world.

### Cited Findings
**Amazon Robotics (Kiva drive units / Proteus / Sequoia)**
- Amazon's DeepFleet blog claims the model "can already help assign tasks to our robots and route them around potential congestion," increasing deployment efficiency by 10% (company claim) — [Amazon Science blog](https://www.amazon.science/blog/amazon-builds-first-foundation-model-for-multirobot-coordination) (via search summary; not fetched)
- Amazon/USC research on lifelong MAPF (RHCR, see Q2) models the warehouse problem as agents "constantly assigned new goal locations," with a centralized windowed planner replanning on a rolling horizon — [Li et al., AAAI 2021](https://ojs.aaai.org/index.php/AAAI/article/view/17344); [arXiv 2005.07371](https://arxiv.org/pdf/2005.07371)

**Ocado (Hive/grid)**
- Ocado describes an "AI 'air traffic' control system" that orchestrates the fleet and communicates with each bot 10 times per second — [Ocado Group – Our technology](https://www.ocadogroup.com/osp/our-technology)
- Radio coordination slices the time/frequency spectrum into cells, each robot getting its own cell (central comms architecture) — [Ingenia, "Hives of activity"](https://ingenia.org.uk/articles/hives-of-activity/)
- An Ocado Innovation patent claims a control unit that "may use one or more machine learning techniques" to control transporting devices on the grid (no RL specified) — [CIPO patent 2950971](https://brevets-patents.ic.gc.ca/opic-cipo/cpd/eng/patent/2950971/summary.html)
- Ocado's deep RL use publicly described is in robotic **picking/packing**, not grid traffic — [Ocado careers – robotics](https://careers.ocadogroup.com/teams/technology/robotics); [TechInformed, four things Ocado does with AI/ML](https://techinformed.com/four-cool-things-ocado-does-with-ai-and-ml-to-improve-its-robotic-workforce/)

**AutoStore (cube grid)**
- "Router" software (launched 2020): every route for every robot is recalculated every second using "several proprietary algorithms constantly evaluating and reevaluating travel efficiency" — [AutoStore insights – Router](https://www.autostoresystem.com/insights/router-is-a-game-changer-solution-for-material-handling-and-logistics)
- Claimed robot productivity gains up to 40% — [Robotics & Automation News 2020](https://roboticsandautomationnews.com/2020/09/29/autostore-new-router-system-improves-warehouse-robotic-productivity-by-up-to-40/36862); AutoStore's own announcement claimed throughput gains up to 4x (inconsistent framings; both vendor claims) — [AutoStore news](https://www.autostoresystem.com/news/introducing-the-router-game-changing-productivity-software-to-solve-growth-issues-for-ecommerce?hsLang=en)

**Symbotic**
- Proprietary routing algorithm for hundreds of bots; assigns each bot a pick or place action based on the most optimal route, exploring route combinations and orchestrating the fleet in parallel; claims 20–25% productivity improvement to date — [Symbotic blog – routing algorithm](https://www.symbotic.com/blog/sophisticated-mobile-robot-routing-algorithm/); [Symbotic software](https://www.symbotic.com/symbotic-system/software/)
- Fleet management "evaluates billions of possibilities every second across hundreds of CPU cores, replanning roughly every five seconds"; cites a **reinforcement learning method that decides which robots have priority** when the fleet replans paths — [Symbotic blog – "The bottleneck for dense storage isn't robot performance, it's the traffic"](https://www.symbotic.com/blog/the-bottleneck-for-dense-storage-isnt-robot-performance-its-the-traffic/) (via search summary)
- Patent counts inconsistent across Symbotic pages (1,050+ issued/pending vs 275+ awarded/600+ filed) — [Symbotic](https://symbotic.com/innovation-insights); [CB Insights](https://www.cbinsights.com/company/symbotic)

**Locus Robotics (collaborative AMRs)**
- LocusONE described as an AI-driven orchestration platform with "proprietary AI agents that orchestrate orders, optimize fleet performance, and synchronize labor" — [Locus – LocusONE](https://locusrobotics.com/locusone)
- LocusINTELLIGENCE (Mar 10 2025): AI BI layer adjusting to volume, seasonal spikes, labor constraints, integrated with WMS — [SDCExec](https://www.sdcexec.com/warehousing/automation/news/22935565/locus-robotics-locus-robotics-introduces-aidriven-warehouse-automation); [MMH](https://www.mmh.com/article/ai_driven_warehouse_automation_from_locus/Locus_Robotics)
- Claimed 8B+ tasks executed, 360+ sites (vendor) — [Locus Robotics](https://locusrobotics.com)

**GreyOrange (GreyMatter)**
- GreyMatter: AI-powered platform coordinating robots and workflows, multi-vendor via open API; claims ~1M real-time optimizations/minute across 100+ sites and 10,000+ robots — [Robotics 24/7](https://www.robotics247.com/article/how-greyorange-greymatter-makes-warehouse-orchestration-intelligent); [Control Design – Dematic partnership](https://www.controldesign.com/industry-news/news/55371415/dematic-collaborates-with-ai-powered-warehouse-orchestration-software-provider-greyorange)
- DeepNav (with Google Cloud, Vertex AI) uses reinforcement learning for AMR navigation; claims up to 80% shorter deployment times; GreyMatter Foundry AI simulator announced Apr 13 2026 — [AOL/press release Apr 2026](https://lite.aol.com/pf/story/0022/20260413/9688458.htm) (via search summary)

**Geek+**
- "Warehouse Brain" = RMS (Robot Management System) + WES + Intelligent Operations Platform; an "Orchestration Intelligence" layer handles task assignment, route planning, traffic management, resource allocation via multi-robot scheduling algorithms — [Geek+ IOP blog](https://www.geekplus.com/resources/robotics-blogs/geek-launches-next-generation-intelligent-operation-platform-iop); [Geek+ HKEX prospectus](https://www1.hkexnews.hk/listedco/listconews/sehk/2025/0709/11751502/sehk25062200170.pdf)
- Feb 2026 RMS upgrade analyzes task loads, traffic and robot travel history to **predict robot arrival times** at workstations — [Geek+ RMS upgrade](https://www.geekplus.com/resources/robotics-blogs/geek-rms-major-upgrade-redefine-flexibility-safety-and-ease-of-use)
- RoboShuttle Hyper (Aug 2026): scheduling claimed to coordinate up to 5,000 robots over 50,000 m² and 3M locations — [Robotics 24/7](https://www.robotics247.com/article/geekplus-unveils-roboshuttle-hyper-tote-to-person-climbing-amr/Geekplus)
- "24/7 Warehouse Autonomy Plan" for self-optimizing operation — [press release](https://www.webdisclosure.com/press-release/geek-unveils-247-warehouse-autonomy-plan-to-advance-self-optimizing-around-the-clock-operation-FGxwzVGzS1y)

**Open-RMF (open-source, multi-fleet)**
- Traffic coordination via a shared space-time "Unified Traffic Schedule" where fleets publish intended trajectories and conflicts are resolved by negotiation (a more decentralized, multi-vendor model) — [RoSCon 2024 – State of Open-RMF](https://roscon.ros.org/2024/talks/The_State_of_Open-RMF.pdf)
- Task allocation: `rmf_task::TaskPlanner` solves optimal allocation of tasks among available robots; tasks can also be directly assigned — [open-rmf/rmf_task GitHub](https://github.com/open-rmf/rmf_task)
- Large-fleet resource contention handled with reservation nodes/wait points and a Rust `rmf_reservations` library — [RoSCon 2024 talk](https://roscon.ros.org/2024/talks/OpenRMF_and_the_Challenge_of_Resource_Contention_in_Large-Scale_Robot_Fleets.pdf)

**Truck loading/unloading**
- Pickle Robot: combines generative AI, classic ML models, sensors/cameras; supplementary models control grip-point selection, path planning, error detection; $50M Series B, ~30 systems ordered for 2025 — [The Robot Report](https://www.therobotreport.com/pickle-robot-gets-orders-over-30-unloading-systems-plus-50m-funding/); [SC247](https://www.supplychain247.com/article/pickle-robot-artificial-intelligence-truck-unloading-raises-50-million); [MIT News Dec 2025](https://news.mit.edu/2025/robots-spare-warehouse-workers-heavy-lifting-1205)
- Boston Dynamics Stretch at DHL: 10 million robotic case unloads; 2025 agreement for 1,000+ more units — [DHL press Nov 2026](https://www.dhl.com/us-en/home/press/press-archive/2026/dhl-supply-chain-doubles-down-on-digitalization-strategy-pilots-adaptive-robotics-and-ai-orchestration.html); [MMH](https://www.mmh.com/article/dhl_group_signs_mou_with_boston_dynamics_for_additional_1000_robot_deployment)

### Inferences
- The industry pattern is "centralized optimizer + fast replanning loop + ML for prediction/priority heuristics." Learned components are inserted where the combinatorial solver needs estimates (ETA, congestion) or tie-breaking (priority ordering), consistent with Symbotic's RL-for-priority and Geek+'s arrival prediction.
- Truck unloading robots are mostly single-robot manipulation problems; ML is used for perception/grasping, not fleet assignment. Fleet-level assignment of unloaders to docks is not publicly described.

### Gaps
- No vendor (other than Amazon's DeepFleet paper) publishes algorithmic detail of production task assignment; Symbotic's RL-priority "paper" could not be identified/fetched.
- Exotec (Skypod) and Dexterity: no public description of fleet scheduling or AI found in this session.
- Amazon Proteus/Sequoia-specific orchestration details not found in this session.
- Classic Kiva literature (e.g., Wurman/D'Andrea/Mountz 2008 AI Magazine on coordinating hundreds of warehouse robots) not re-verified this session.

## What has Amazon published about DeepFleet and learned fleet coordination? Amazon Science papers on lifelong MAPF?

### Takeaway
DeepFleet (announced ~July 1 2025 alongside Amazon's 1 millionth robot) is a suite of multi-agent foundation models trained on fleet movement data from hundreds of thousands of robots, claimed to improve fleet travel efficiency by ~10% (framed by Amazon as an estimate/projection). Its arXiv paper (2508.08574) compares four architectures; Amazon also co-authored the canonical lifelong-MAPF paper RHCR (AAAI 2021).

### Cited Findings
- DeepFleet announced with Amazon's 1 millionth robot (Japan FC); claimed to improve robot fleet travel efficiency by 10%, described like "an intelligent traffic management system"; built with internal warehouse data and AWS tools incl. SageMaker — [About Amazon](https://www.aboutamazon.com/news/operations/amazon-million-robots-ai-foundation-model?utm_); [Digital Commerce 360](https://www.digitalcommerce360.com/2025/07/03/amazon-deepfleet-ai-model-for-robotics/)
- Later Amazon wording: "boosting robot travel efficiency by an estimated 10%" — treat as projection — [About Amazon](https://www.aboutamazon.com/md/news/operations/amazon-million-robots-ai-foundation-model)
- Forrester analyst caution: success with SageMaker doesn't mean it works for every enterprise — [TechTarget](https://www.techtarget.com/searchenterpriseai/news/366626747/Amazon-foundation-model-for-robots-shows-whats-possible)
- Paper: "DeepFleet: Multi-Agent Foundation Models for Mobile Robots," Ameya Agaskar + 19 authors, v1 Aug 12 2025, v2 Nov 21 2025 — [arXiv 2508.08574](https://arxiv.org/abs/2508.08574)
- Four architectures: (1) robot-centric autoregressive decision transformer over robot neighborhoods; (2) robot-floor cross-attention; (3) image-floor convolutional encoding of a fleet-wide image; (4) graph-floor temporal attention + GNN. Robot-centric and graph-floor (asynchronous state updates, localized interaction structure) "show the most promise" — [arXiv 2508.08574](https://arxiv.org/html/2508.08574v2) (via search summary)
- Training data: robot positions, goals, interactions from hundreds of thousands of robots worldwide; intended applications: congestion forecasting, adaptive routing, proactive rescheduling — [arXiv](https://arxiv.org/pdf/2508.08574); [Amazon Science blog](https://www.amazon.science/blog/amazon-builds-first-foundation-model-for-multirobot-coordination)
- Lifelong MAPF: Li, Tinka, Kiesel, Durham (Amazon Robotics), Kumar, Koenig (USC), "Lifelong Multi-Agent Path Finding in Large-Scale Warehouses," AAAI 2021 — Rolling-Horizon Collision Resolution (RHCR) decomposes lifelong MAPF into windowed MAPF instances; scales to 1,000 agents (~38.9% of empty cells) in simulated warehouse maps — [AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/17344); [arXiv 2005.07371](https://arxiv.org/pdf/2005.07371); press: [VentureBeat](https://venturebeat.com/ai/amazons-ai-tool-can-plan-collision-free-paths-for-1000-warehouse-robots), [USC Viterbi](https://viterbischool.usc.edu/mediacoverage/ai-tool-can-plan-collision-free-paths-for-1000-warehouse-robots/)

### Inferences
- DeepFleet is positioned primarily as a **predictive world model** of fleet dynamics (forecasting where robots will be), which can then inform assignment/routing — not (publicly) as a replacement for the classical planner. The 10% figure is a business-level claim with no published measurement methodology.
- Evaluation in RHCR is simulation-only; it shows the academic/industry lineage (centralized windowed MAPF) likely underlying production traffic planners.

### Gaps
- Full text of DeepFleet paper and Amazon Science blog could not be fetched (domains blocked); parameter counts, quantitative prediction metrics, and scaling results not captured.
- Whether DeepFleet is deployed in closed-loop control vs advisory forecasting is unclear from available summaries.

## Ocado's published work on grid control and RL/simulation (digital twins)

### Takeaway
Ocado publicly describes centralized "air traffic control" of the Hive (10 Hz comms per bot) and a simulation-first engineering approach where the real control software is connected to a simulation model; ML is claimed in patents generically, and deep RL is publicly tied to picking, not grid routing.

### Cited Findings
- 10 messages/s per bot; AI air-traffic control — [Ocado Group](https://www.ocadogroup.com/osp/our-technology)
- Simulation-first approach; actual control software connected to simulation model; robotics simulation used to test bot coordination and control strategies — [Ocado newsroom – From virtual models to real-world performance](https://www.ocadogroup.com/newsroom/stories/from-virtual-models-to-real-world-performance); [Ocado careers](https://careers.ocadogroup.com/teams/technology/robotics)
- Patent claims ML techniques for controlling grid transporting devices — [CIPO 2950971](https://brevets-patents.ic.gc.ca/opic-cipo/cpd/eng/patent/2950971/summary.html)
- A 2022 arXiv MARL warehouse order-picking paper surfaced in searches is academic, not Ocado production — [arXiv 2212.11498](https://arxiv.org/pdf/2212.11498v2.pdf)

### Inferences
- Ocado's digital-twin practice (software-in-the-loop simulation) is the clearest example of simulation being used to validate centralized grid controllers before deployment.

### Gaps
- No Ocado-authored paper on RL for grid traffic control was found.

## Role of simulation / digital twins (NVIDIA Omniverse/Isaac, KION/Accenture "Mega")

### Takeaway
Since CES Jan 2025, NVIDIA's "Mega" Omniverse Blueprint has been the flagship reference workflow for testing robot fleets in facility digital twins; KION (with Accenture) is first adopter, connecting its WMS to assign tasks to virtual robots. Vendors (GreyOrange Foundry 2026, Ocado) increasingly market simulators. No quantitative outcomes published.

### Cited Findings
- Mega announced at CES as a blueprint for developing, testing and optimizing physical AI and robot fleets at scale in a digital twin before deployment — [NVIDIA blog](https://blogs.nvidia.com/blog/mega-omniverse-blueprint)
- KION first adopter with Accenture; digital twin integrated with KION WMS assigns tasks like moving goods from buffer to storage to virtual robots — [KION newsroom, Jan 7 2025](https://www.kiongroup.com/en/Newsroom/Story-Categories/Innovation/Article/KION-Teams-with-NVIDIA-and-Accenture-to-Optimize-Supply-Chains-with-AI-Powered-Robots-and-Digital-Twins.html?storyid=55296)
- Accenture uses Mega in AI Refinery for Simulation and Robotics; tracks KPIs (throughput, task completion time, safety incidents, error rates) — [Accenture case study](https://www.accenture.com/us-en/case-studies/technology/ai-robots-transforming-warehouses)
- Mega available in preview on build.nvidia.com as reference workflow for simulating multi-robot fleets — [NVIDIA "Into the Omniverse"](https://blogs.nvidia.com/blog/how-digital-twins-scale-industrial-ai/)
- GreyMatter Foundry AI simulator (Apr 2026) models warehouse performance and build-out costs — [press release](https://lite.aol.com/pf/story/0022/20260413/9688458.htm)

### Inferences
- Digital twins serve two roles: (1) design/what-if planning, (2) software-in-the-loop testing of the fleet manager — and are the natural training ground for any RL-based dispatcher.

### Gaps
- No published quantitative results from KION/Mega deployments.

## Market/industry trends 2024–2026 for AI in warehouse orchestration

### Takeaway
2025–2026 marketing has shifted to "AI orchestration" / "agentic" control layers spanning robots, people and WMS (Locus AI agents, GreyMatter, Geek+ Warehouse Brain, DHL AI orchestration pilots), plus foundation models (DeepFleet) and RL-based navigation (GreyOrange DeepNav). Multi-vendor orchestration is a recurring theme.

### Cited Findings
- DHL Supply Chain (Nov 2026) moving AI orchestration from PoC into live sites as a "control center connecting data, AI agents, robotics, people and other machinery"; 9,000+ robots; agentic AI first on low-risk tasks — [DHL press](https://www.dhl.com/us-en/home/press/press-archive/2026/dhl-supply-chain-doubles-down-on-digitalization-strategy-pilots-adaptive-robotics-and-ai-orchestration.html); [Robotics & Automation News](https://roboticsandautomationnews.com/2026/11/15/dhl-supply-chain-pilots-adaptive-robotics-and-ai-orchestration-in-warehouse-operations/107189/)
- Dematic to resell GreyMatter orchestration — [Control Design](https://www.controldesign.com/industry-news/news/55371415/dematic-collaborates-with-ai-powered-warehouse-orchestration-software-provider-greyorange)
- Geek+ profitability and "embodied intelligence" framing (Mar 2026); 2026 interim orders up 35.5% — [Geek+ news](https://www.geekplus.com/resources/news/geekplus-hits-profitability-milestone-with-31.6-yoy-revenue-growth-fueled-by-embodied-intelligence-driven-tech-innovation); [Geek+ interim](https://www.geekplus.com/resources/news/subscription-based-services-boom-geek-reports-2026-interim-results-orders-up-35.5-breakthroughs-across-the-business-spectrum)
- Warehouse automation investment continuing despite projected slowdown — [FreightWaves](https://www.freightwaves.com/news/warehouse-automation-surging-ahead-despite-predicted-slowdown)

### Inferences
- "AI" in vendor messaging usually means prediction + optimization layers and LLM/agentic interfaces on top of deterministic fleet controllers; true learned closed-loop dispatch at scale is publicly evidenced only by Amazon (DeepFleet, partially) and Symbotic (RL priority, by blog).

### Gaps
- No reliable market-size figure verified (one headline cited $11.86B AI warehouse robotics market for 2026; underlying report not seen).
