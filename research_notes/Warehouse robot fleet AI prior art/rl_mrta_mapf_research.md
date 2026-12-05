# Learning-based and Classical Methods for MRTA and Lifelong MAPF / MAPD in Warehouses

Method note: arxiv.org and ifaamas.org could not be fetched in this session (network-blocked), so every finding below comes from search-engine snippets of the primary pages, not full-text reads. Exact table numbers that did not appear in snippets are listed as gaps. Claims marked "(background, unverified here)" come from prior knowledge and were not confirmed by a source this session.

## Q1. Classical baselines: which are strongest for throughput in lifelong warehouse settings?

### Takeaway
No single classical method is strongest everywhere. Windowed search (RHCR, built on PBS/ECBS) gives the highest throughput at low-to-moderate density, but its runtime grows quickly and its throughput collapses at around 150+ agents on the standard warehouse map under a 1 s cap. At high density and large scale (thousands of agents, 1 s per step), PIBT-family methods are what work, usually with guidance graphs or traffic-flow costs added and LNS refinement (WPPL, the 2023 LoRR winner). In 2026 the frontier moved to guided PIBT and LaCAM variants. For task assignment, Token Passing (greedy) is the classic baseline. Regret-based, Hungarian and flow-based global assignment beat it, and the strongest practical reference is the 2024 LoRR scheduler winner (a heuristic ranking of agent-task pairs).

### Cited Findings
**Task assignment baselines (MAPD)**
- Ma et al. (AAMAS 2017) introduced MAPD with decentralized Token Passing (TP), TP with Task Swaps (TPTS), and a centralized Hungarian-based method. TP is described as the best choice when real-time computation matters. — [Ma et al. 2017](https://arxiv.org/pdf/1705.10868); [Chen et al. RA-L 2021 summary](https://arxiv.org/html/2110.14891)
- TP assigns tasks greedily: a token passes among agents, and each agent in turn claims a task and plans its path. — [Flow-based TA, 2025](https://arxiv.org/pdf/2508.05890)
- Chen et al. (RA-L 2021) found that regret-based marginal-cost assignment (RMCA) gives better solution quality than greedy marginal-cost assignment (MCA), with lower runtime per timestep. They also report "convincing improvement" over TPTS. — [Chen et al. 2021](https://arxiv.org/html/2110.14891)
- Xu, Li, Koenig et al. (Multi-Goal MAPD, 2022) found that Hungarian-based insertion beat a greedy heuristic for the initial assignment (offline or semi-online setting). — [MG-MAPD](https://arxiv.org/pdf/2208.01223)
- A 2025 flow-based task assignment paper for large-scale online MAPD measures throughput as tasks completed over 1000 timesteps. It finds global optimization of task-to-agent assignment valuable when its overhead is small, and it scales to 10,000 agents. — [Flow-Based Task Assignment, 2025](https://arxiv.org/html/2508.05890v1)
- 2024 LoRR scheduler winner: "TSentry" by team No Man's Sky, a heuristic that ranks agent-task pairs with a customized cost metric. GRAND (2025) uses it as its strongest baseline. — [GRAND](https://arxiv.org/html/2512.03194v3)

**Lifelong path planning baselines**
- RHCR (Li et al., AAAI 2021, "Lifelong MAPF in Large-Scale Warehouses") splits the lifelong problem into windows. Each window plans collision-free paths for the whole fleet, executes the first few steps, and replans. Its high-throughput quality comes with costly full-fleet replanning in large or dense fleets. — [Li et al.](https://arxiv.org/pdf/2005.07371); [RL-RH-PP, JAIR 2026](https://arxiv.org/abs/2603.23838)
- On the RHCR warehouse map, RHCR clearly beats other solvers up to 128 agents. At 160–192 agents, RHCR with a 1 s cap "degrades dramatically". — [Learn to Follow, AAAI 2024](https://arxiv.org/pdf/2310.01207)
- GGO paper: RHCR throughput "quickly drops after 150 agents", while PIBT throughput keeps rising with more agents. Guidance graph optimization cuts the PIBT-to-RHCR throughput gap from 24.2% to under 4.2%. — [Guidance Graph Optimization, Zhang et al. 2024](https://arxiv.org/html/2402.01446.pdf)
- Traffic Flow Optimisation (Chen et al., AAAI 2024) adds congestion costs to guide paths. It reports substantial throughput gains over PIBT and plans for 10,000+ agents. — [TFO](https://arxiv.org/html/2308.11234)
- In the POGEMA benchmark (ICLR 2025), search-based RHCR gave the best lifelong results among the solvers compared, including learned ones. — [POGEMA](https://arxiv.org/html/2407.14931)
- A 2026 study of learning-guided prioritized planning finds PIBT "remains the fastest but yields clearly lower throughput". — [RL-RH-PP](https://arxiv.org/html/2603.23838)
- Lifelong LaCAM with Local Guidance (2026 preprint) reports higher throughput than RHCR on empty-48-48, random-64-64-10 and warehouse-10-20-10-2-2 with roughly 90% less runtime. On a bottleneck map it reports +81% throughput with 96% less runtime. Its guided PIBT variant gains about 30% throughput over PIBT on dense warehouse instances. It also states that PIBT and LaCAM "remain stable, but highly suboptimal in dense settings". — [LLLG](https://arxiv.org/pdf/2605.16855)
- GD-RHCR (2026 preprint, group-decentralized RHCR) reports up to +57.7% throughput over PIBT and over collapsed RHCR, with the largest gain on warehouse-10-20-10-2-1. — [GD-RHCR](https://arxiv.org/html/2608.17928v1)
- One-shot warehouse MAPF at 1,000 agents (non-peer-reviewed GitHub reimplementation): success rates were LaCAM* 100%, PIBT+swap 84%, MAPF-LNS2 47%, LaCAM 43%, PIBT 43%, EECBS 41%, PBS 0%. — [lacam-warehouse-mapf repo](https://github.com/UdhavMalpani/lacam-warehouse-mapf)
- The 2023 LoRR winner (Team Pikachu: He Jiang, Yulun Zhang, Rishi Veerapaneni, Jiaoyang Li) used Windowed Parallel PIBT-LNS (WPPL), "essentially a combination of PIBT, LNS and RHCR", plus a guidance graph against congestion. It reused LaCAM2 code for PIBT and won the Overall Best and Fast Mover tracks (2nd in Line Honours, which Team Shadoks won). — [MAPF-LRR2023 repo](https://github.com/DiligentPanda/MAPF-LRR2023); [LoRR news](https://www.leagueofrobotrunners.org/news)
- LoRR setting: up to 10,000 agents, density up to 97.7%, a 1 s planning limit per step, and an action model with heading and rotation. The paper notes that Amazon fulfillment centers can have more than 4,000 robots. — [Jiang et al., SoCS 2024](https://arxiv.org/html/2404.16162v1)
- 2024 LoRR: Team No Man's Sky won the grand prize in the Combined, Planner and Scheduler tracks, plus Line Honours. The Scheduler track optimises task assignment given a default planner. — [LoRR 2024 Expo](https://www.leagueofrobotrunners.org/news). HSE University says a team led by Anton Andreychuk won first place in all categories ([HSE](https://www.hse.ru/en/news/1027107039.html)). This probably refers to the same entry, but the HSE page does not name the team, so it is unconfirmed.

### Inferences
- For a grid-warehouse project, the planner baselines to run are: (a) RHCR (PBS-based) at moderate density, (b) PIBT / LaCAM(*) at high density or large scale, (c) PIBT with a guidance graph or traffic-flow costs (GGO/TFO), and (d) WPPL (the open-source 2023 LoRR winner) as the strongest practical package. All are open source from the Li/Koenig/Okumura groups.
- Task-assignment baselines to run: greedy nearest-task, TP/TPTS, Hungarian re-solved each step (or batched), regret-based MCA, and the 2024 LoRR scheduler winner (open-sourced under the competition rules) running in the LoRR start-kit. Beating only TP or greedy is a weak result.
- (Background, unverified here) PIBT is from Okumura et al. 2019/2022. winPIBT is its windowed variant. LaCAM / LaCAM* (Okumura, AAAI/IJCAI 2023) are complete and eventually optimal configuration-space searches that use PIBT as the successor generator. MAPF-LNS / MAPF-LNS2 are from Li et al. (IJCAI 2021, AAAI 2022). CBS and ECBS are seminal (Sharon et al. 2015; Barer et al. 2014). They are rarely used directly in lifelong runs at scale except inside RHCR windows.

### Gaps
- I found no single apples-to-apples benchmark of RHCR vs PIBT vs LaCAM* vs WPPL on one warehouse map. The numbers above come from different papers, maps and time limits.
- Exact throughput tables from GGO, TFO and the 2025 flow-based assignment paper were not retrieved (arXiv blocked).
- The 2024 LoRR winner's full method is not documented beyond GRAND's one-line description.

## Q2. Learned approaches and their benchmark results

### Takeaway
End-to-end learned MAPF policies (PRIMAL/PRIMAL2, DCC, SCRIMP, Follower, MAPF-GPT, SePar) mostly beat other learned methods. In lifelong warehouse settings they generally do not beat well-tuned search-based solvers on throughput, though they win on speed and scaling under tight time caps. The strongest learned results come from imitating a strong classical expert (SILLM imitating WPPL), or from learning a component inside a classical planner: guidance, priorities, or high-level dispatch (RL-RH-PP, GRAND). For task assignment, attention- and graph-based RL (RTAW, CapAM) shows gains of up to about 14% over greedy and regret heuristics in its own setups. MARL on RWARE is a benchmark for algorithms rather than a source of state-of-the-art throughput.

### Cited Findings
**End-to-end learned path planning**
- PRIMAL2 (lifelong, RA-L 2021): windowed PBS gets higher throughput up to 512 agents. PRIMAL2 has "slightly more moderate throughput but plans drastically faster", performs "comparably" overall and scales to 2048 agents. — [PRIMAL2](https://arxiv.org/pdf/2010.08184)
- Follower / Learn to Follow (AAAI 2024): beats learned competitors on throughput and generalization and beats a rule-based solver. It is an order of magnitude faster than a state-of-the-art search solver, but RHCR wins up to 128 agents on the warehouse map. — [Learn to Follow](https://arxiv.org/pdf/2310.01207)
- In one-shot MAPF, SCRIMP outperforms DCC on performance, cooperation and out-of-distribution metrics. — [POGEMA](https://arxiv.org/html/2407.14931)
- MAPF-GPT (AAAI 2025) is a transformer trained by imitation learning on expert MAPF solutions. It outperforms DCC and SCRIMP on Random and Mazes maps. On Warehouse, SCRIMP is better above 128 agents, which the authors attribute to SCRIMP's value-based tie-breaking. The full 6M model scores 94.1% on Warehouse in the ablation. Zero-shot MAPF-GPT-6M is competitive with learned lifelong solvers, and the paper also evaluates fine-tuning. — [MAPF-GPT](https://arxiv.org/pdf/2409.00134)
- MAPF-GPT-DDG (IROS 2025) fine-tunes MAPF-GPT with Delta Data Generation, a reward-free active-learning loop that finds and corrects policy failures. It is compared with MAPF-GPT, SCRIMP, DCC and EPH on Random, Mazes, Warehouse and city tiles. — [MAPF-GPT-DDG repo](https://github.com/Cognitive-AI-Systems/MAPF-GPT-DDG); [paper](https://arxiv.org/pdf/2506.23793)
- SILLM (Jiang et al., AAAI 2025, "Deploying Ten Thousand Robots") is scalable imitation learning for lifelong MAPF. Its expert is the windowed PIBT-LNS (WPL) from the 2023 LoRR winning entry. It plans 10,000 agents in under 1 s per step, beats learned and search baselines on six large maps (average +137.7% throughput over one baseline group; the second figure was cut off), beats the 2023 LoRR winner, and was validated with 10 real plus 100 virtual robots in a mock warehouse. The authors note that most learned solvers, such as PICO and SCRIMP, fail to beat scalable PIBT-style search. — [SILLM](https://arxiv.org/html/2410.21415v2); [project page](https://diligentpanda.github.io/SILLM)
- Sequence Pathfinder / SePar (2025 preprint) treats MAPD as sequence modeling with a transformer, so decision complexity grows linearly instead of exponentially with agents. It outperforms learned methods, uses a real-world warehouse simulator plus POGEMA, and stresses that imitation learning is needed on warehouse maps. A secondary review reports linear inference time versus LaCAM2's superlinear planning time (unverified). — [SePar](https://arxiv.org/html/2509.23778v2); [review](https://www.themoonlight.io/review/sequence-pathfinder-for-multi-agent-pickup-and-delivery-in-the-warehouse)
- Neural ATTF (2025) adds a priority-guided task matching (PGTM) module that prioritises delayed agents and assigns tasks to the nearest agents, aiming at continuity and throughput. — [Neural ATTF](https://arxiv.org/html/2504.15130v1)

**Learned guidance and components inside classical planners**
- GGO (Zhang et al., IJCAI 2024) optimises guidance graphs offline with CMA-ES and a learned update model, closing most of the PIBT-to-RHCR gap (24.2% down to under 4.2%). — [GGO](https://arxiv.org/html/2402.01446.pdf)
- RL-RH-PP (Zheng, Ma, Araki, Chen, Wu; JAIR 2026): an attention-based RL policy picks priority orders for rolling-horizon prioritized planning (a POMDP formulation). It steers agents away from congestion and "significantly boosts throughput" in dense warehouse settings. The authors state that ML's superiority over search "remains inconclusive", and they omit PRIMAL2 and Follower because these "failed to consistently outperform" RHCR. — [RL-RH-PP](https://arxiv.org/html/2603.23838)

**Learned task assignment / MRTA**
- RTAW (ICRA 2023): attention-based PPO policy for warehouse task allocation with a travel-delay reward. Compared with greedy and regret-based baselines it improves total travel delay by up to 14% (25–1000 s) and scales to 1000 robots in simulation. — [RTAW](https://arxiv.org/abs/2209.05738)
- CapAM (2022): graph RL with capsule attention for MRTA with deadlines and capacities. It completes more tasks and decides more than 10x faster than standard non-learning online MRTA methods on unseen scenarios. — [CapAM](https://arxiv.org/pdf/2205.03321)
- GRAND (2025 preprint): a hierarchical MAPD scheduler. An RL-trained transformer-style graph network produces global guidance, which a min-cost flow turns into region-to-region rebalancing, followed by small local assignment problems, all within 1 s per step. On LoRR warehouse benchmarks with up to 500 agents it reports up to +10% throughput over the 2024 LoRR scheduler winner, mainly on medium-sized instances. — [GRAND](https://arxiv.org/html/2512.03194v3)
- RWARE (Papoudakis et al., NeurIPS 2021 Datasets & Benchmarks): a simplified shelf-to-workstation warehouse (tiny 10x11 up to large 16x29) used to compare independent learning, centralised policy gradient and value decomposition with EPyMARL. — [Papoudakis et al.](https://ar5iv.labs.arxiv.org/html/2006.07869); [RWARE repo](https://www.github.com/uoe-agents/robotic-warehouse)
- Krnjaic et al. (2022), hierarchical MARL for warehouses with robots and human pickers (TA-RWARE): better sample efficiency than baseline MARL and higher pick rates than several established industry heuristics. — [Krnjaic et al.](https://arxiv.org/html/2212.11498v3)
- HSC-Net (Scientific Reports 2026): role-based warehouse coordination with a centralised graph-attention critic over a sector graph, used only during training (CTDE). — [HSC-Net](https://www.nature.com/articles/s41598-026-63868-3)

### Inferences
- The pattern is consistent: learned policies that imitate a strong classical expert (SILLM to WPPL, MAPF-GPT to LaCAM-type experts) or that steer a classical solver (GGO, RL-RH-PP, GRAND) are the ones that match or beat classical throughput. Pure RL path planners do not.
- MAPF-GPT and SCRIMP are strong learned path-planning baselines in POGEMA. SILLM is the strongest learned lifelong solver at warehouse scale that I found.

### Gaps
- MAPF-GPT's lifelong table (Table 2) and MAPF-GPT-DDG's lifelong numbers were not retrieved.
- SILLM's second headline throughput figure was cut off in the snippet.
- No source found describing a learned entry in the LoRR 2023 or 2024 top places. The winners appear to be search and heuristic based.
- No reliable source found on "learning to guide PIBT" beyond GGO and guided-PIBT variants.

## Q3. Hybrid learned high-level + classical low-level: does learning beat classical in task-assignment throughput?

### Takeaway
Yes, but the margins are modest and the evidence is limited. The best documented hybrid, GRAND (RL graph guidance + min-cost flow + local assignment over the LoRR default planner), reports up to +10% throughput over the 2024 LoRR scheduler winner with up to 500 agents, mainly on medium instances. RTAW reports up to 14% lower travel delay than greedy and regret heuristics. Non-learned global optimisation (flow-based, Hungarian, regret) already gives a large part of the gain over greedy TP, so a learned assigner has to be compared against those to be credible.

### Cited Findings
- GRAND: up to +10% throughput over the 2024 LoRR winning scheduler, up to 500 agents, under a 1 s budget per step, gains mainly on medium-sized instances. It is a preprint with no independent replication found. — [GRAND](https://arxiv.org/abs/2512.03194); [secondary summary](https://lacuna.tiptreesystems.com/work/grand-guidance-rebalancing-and-assignment-for-networked-dispatch-in-multi-agent/wrk_f67f5d8cd9cd08f6b1717dd9d61aefeb)
- RTAW: up to 14% total-travel-delay improvement over greedy and regret baselines, up to 1000 robots. — [RTAW](https://arxiv.org/abs/2209.05738)
- Flow-based (non-learned) global assignment is valuable when its overhead is small and scales to 10,000 agents. — [Flow-based TA](https://arxiv.org/html/2508.05890v1)
- Regret-based assignment beats greedy marginal-cost assignment with less runtime. — [Chen et al. 2021](https://arxiv.org/html/2110.14891)
- Krnjaic et al.: hierarchical MARL achieves higher pick rates than established industry heuristics in TA-RWARE. — [Krnjaic et al.](https://arxiv.org/html/2212.11498v3)
- In priority assignment (a different kind of high-level decision), RL-RH-PP uses learning on top of classical prioritized planning and reports significant throughput gains in dense warehouses. — [RL-RH-PP](https://arxiv.org/html/2603.23838)

### Inferences
- A realistic target for a learned assigner over classical planning is single-digit to around 10% throughput over the strongest heuristic scheduler. Gains are likely largest at medium density where congestion-aware dispatch matters. Gains tend to shrink at low density (where nearest-task greedy is near optimal) and at very high density (where the planner is the bottleneck).
- To be credible, a project needs: the same planner for all assigners, the LoRR start-kit or a comparable setup, a fixed time budget per step, and baselines of greedy, TP, Hungarian/flow, and the LoRR 2024 scheduler.

### Gaps
- No head-to-head study was found comparing a learned assigner with Hungarian or TP on identical lifelong warehouse instances with published throughput numbers.
- No scaling curve of learned-assignment gain versus agent count beyond GRAND's 500 agents was found.

## Q4. Known pitfalls

### Takeaway
Main risks: (1) congestion and myopic windowed planning reduce throughput at high density; (2) tight time limits (1 s per step) are where search methods break and where learned methods are claimed to help; (3) learned solvers often fail to beat search in lifelong settings, and comparisons are inconsistent (different maps, time caps, metrics); (4) PIBT-style and learned policies produce oscillations and wasted moves; (5) idealized grid models diverge from real kinodynamics and execution uncertainty.

### Cited Findings
- Three open challenges in LoRR-style lifelong MAPF: limited planning time (calls for anytime and parallel CPU/GPU planning); congestion and myopia of windowed planning (remedies: guidance, traffic rules, traffic prediction, real-time search, choosing the optimal agent count); and the gap to reality (kinodynamics, execution uncertainty, evolving systems). — [Jiang et al. SoCS 2024](https://arxiv.org/html/2404.16162v1)
- RHCR's throughput collapses at 160–192 agents with a 1 s cap, so results depend on the time budget. — [Learn to Follow](https://arxiv.org/pdf/2310.01207); [GGO](https://arxiv.org/html/2402.01446.pdf)
- Learned solvers like PRIMAL2 and Follower "failed to consistently outperform" RHCR, and ML superiority "remains inconclusive". — [RL-RH-PP](https://arxiv.org/html/2603.23838)
- Most learned solvers (PICO, SCRIMP) fail to beat scalable PIBT-style search. — [SILLM](https://arxiv.org/html/2410.21415v2)
- Fast learned policies and PIBT produce redundant back-and-forth oscillations that compound in lifelong replanning. — [MAPF-Collapse 2025](https://arxiv.org/pdf/2609.39559)
- PIBT and LaCAM are stable but highly suboptimal in dense settings. — [LLLG](https://arxiv.org/pdf/2605.16855)
- LSMART (2026) simulator: design choices can behave differently under realistic AGV execution than under idealized models. — [LSMART](https://arxiv.org/html/2602.15721v1)
- Evaluation inconsistency: MAPF-GPT compares only against learned solvers (DCC, SCRIMP), not PIBT or RHCR, in its main tables. — [MAPF-GPT](https://arxiv.org/pdf/2409.00134); noted in [search synthesis of RL-RH-PP / LLLG context](https://arxiv.org/html/2603.23838)
- Conflicting reports on competition winners (HSE "all categories" versus the official LoRR 2024 listing of No Man's Sky) show the need to cite the official results. — [LoRR](https://www.leagueofrobotrunners.org/news); [HSE](https://www.hse.ru/en/news/1027107039.html)

### Inferences
- Deadlocks and livelocks are a real concern for decentralized learned policies and greedy assignment (agents stuck in corridors). Practitioners usually guard against them with PIBT-style collision shielding or by using a complete planner such as LaCAM. I found no direct source quantifying deadlock rates.
- Reward design: RTAW uses travel delay and the MAPD work uses throughput. A learned assigner should optimise and report throughput (tasks/timestep) over a long horizon (e.g., 1000–5000 steps) to stay comparable with the literature.
- MARL scalability: CTDE MARL on RWARE is tested at small scale (tiny to large maps with few agents). I found no evidence of CTDE MARL scaling to hundreds or thousands of agents with competitive throughput.

### Gaps
- No systematic survey of evaluation inconsistencies in lifelong MAPF / MAPD was found.
- No quantitative sim-to-real gap numbers were found beyond SILLM's small real-robot demo.
- No source found on reward-shaping failures specific to warehouse MRTA.
