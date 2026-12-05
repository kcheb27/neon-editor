# LLM / VLM Planning for Multi-Robot Teams (Warehouse Focus) and RL/Simulator-Feedback Fine-Tuning for Planning

Research note. Method: web search only. arxiv.org could not be fetched directly from this session (DNS blocked), so paper details come from search-result snippets of arXiv, conference and project pages. Numbers should be spot-checked against the PDFs before anyone relies on them. Date compiled: 2026-12-05.

Relevance scale used below, relative to the target project (a fine-tuned small LLM outputs structured JSON instructions to a grid-warehouse robot fleet, on top of classical path planning; trained with SFT on solver plans, then RL with simulator reward):
- **High**: the same architecture or training recipe
- **Medium**: one major component is shared
- **Low**: background only

## Q1. LLM multi-robot planners: what exists, results and limitations

### Takeaway
Nearly all LLM multi-robot planners from 2023 to 2025 use prompted frontier models (GPT-4 class) to decompose household or manipulation tasks and allocate them to a few robots (typically 2–4) in AI2-THOR-style simulators. Reported success rates fall sharply as task count or complexity grows. The strongest systems hand the combinatorial part to a classical tool (PDDL planner, LP/MILP). I found no published work in which an LLM directs a grid-warehouse fleet at scale on top of MAPF. The direct "LLM solves MAPF" line is documented as failing.

### Cited Findings

**Prompted LLM multi-robot task planners**
- **SMART-LLM** (arXiv 2309.10062, Sept 2023). Pipeline: LLM task decomposition, then coalition formation, then task allocation for multi-robot teams. Reported success is about 70% across LLM backbones, well above random and rule-based allocation after decomposition. Removing coalition formation dropped elemental-task success from 1.0 to 0.66. — [SMART-LLM arXiv](https://arxiv.org/pdf/2309.10062)
  - A third-party 2026 evaluation found SMART-LLM handles simple settings (1-1, 1-2) adequately, but its success falls to 19% in a 4-4-line setting as the number of tasks grows. — [LLM-Grounded Dynamic Task Planning with Hierarchical Temporal Logic, arXiv 2602.09472](https://arxiv.org/html/2602.09472)
  - Relevance: medium. This is the canonical decompose-then-allocate baseline, but it is household-domain, prompted only, and works with small teams.
- **RoCo** (arXiv 2307.04738, July 2023). Robot arms each have an LLM agent; the agents hold a dialogue to agree on plans. With environment feedback on failed plans and up to 5 attempts, GPT-4 reaches 86.7% success over 30 runs, averaging 2.73 attempts. — [RoCo arXiv](https://ar5iv.labs.arxiv.org/html/2307.04738)
  - Follow-up MeCo (arXiv 2601.20577) adds similar-task memoization on top of RoCo and raises average success by about 29–32%. On tasks such as Pack Grocery, every method scores low because of collision risk. — [MeCo arXiv](https://arxiv.org/pdf/2601.20577)
  - Relevance: low to medium. Its "replan from simulator feedback" loop runs at inference time, not during training.
- **COHERENT** (arXiv 2409.15146, Sept 2024). LLM planner for heterogeneous robot teams. Best reported overall success is 0.975 in one table row, and the authors say its advantage grows as tasks get harder. — [COHERENT arXiv](https://arxiv.org/html/2409.15146v2)
- **Co-NavGPT** (arXiv 2310.07937, Oct 2023; later a VLM version). A VLM acts as global planner, assigning exploration frontiers to multiple robots for visual semantic navigation. It beats baselines on SR, SPL and DTG. Stated limitations are multi-floor navigation and open-vocabulary detection. — [Co-NavGPT arXiv](https://arxiv.org/pdf/2310.07937)
  - Relevance: medium. The pattern "LLM/VLM assigns goals while classical planners move the robots" matches the target's layering.
- **RoboOS** (arXiv 2505.03673, May 2025). Brain-cerebellum design:
  - a cloud MLLM "brain" (RoboBrain) for multi-robot task planning, tool calls, memory and error correction
  - edge-side skill modules
  - shared spatio-temporal memory

  Demonstrated allocating subtasks across three heterogeneous robots (Unitree humanoid, AgileX dual-arm, RealMan arm). Planning is heuristic and LLM-driven, with no optimality claims. Follow-up RoboOS-NeXT (arXiv 2510.26536) has the brain emit a structured reasoning trace plus a workflow graph to schedule subtasks. — [RoboOS arXiv](https://arxiv.org/html/2505.03673v2); [RoboOS-NeXT](https://arxiv.org/html/2510.26536v1)
  - Relevance: medium on architecture (structured outputs, hierarchical); low on scale.
- **Hierarchical LLM multi-agent framework with prompt optimization** (arXiv 2602.21670, Feb 2026). Task decomposition and allocation are spread over layers of LLM agents, with PDDL-style domains per robot type. The authors only suggest that warehouse automation could be a target; they do not evaluate it. — [arXiv 2602.21670](https://arxiv.org/html/2602.21670v1)
- **Scale-Plan** (arXiv 2603.08814, 2026). LLM pipeline for decomposition, allocation and integration for heterogeneous teams, run in AI2-THOR. — [Scale-Plan](https://arxiv.org/pdf/2603.08814)

**LLM + classical solver hybrids (the closest analogue to "LLM on top of a classical planner")**
- **LLM+P** (arXiv 2304.11477, Apr 2023, Liu, Stone et al.).
  - Method: the LLM translates natural language into a PDDL problem, a classical planner solves it, and the LLM translates the plan back.
  - Result: optimal solutions on most benchmark problems, whereas LLMs alone "fail to provide even feasible plans for most problems."
  - Code: github.com/Cranial-XIX/llm-pddl.
  - Limitation: it does not recognize when a prompt needs the planner.

  — [LLM+P Hugging Face page](https://huggingface.co/papers/2304.11477); [arXiv](https://arxiv.org/abs/2304.11477v3)
- **LaMMA-P** (arXiv 2409.20560, Sept 2024; ICRA 2025). An LM generates PDDL, and a classical planner handles multi-agent long-horizon allocation and planning.
  - Reports 105% higher success rate and 36% higher efficiency than prior LM multi-agent planners.
  - On Complex tasks, success is 0.77 vs SMART-LLM's 0.20.
  - On Compound tasks its GPT-4o variant trailed SMART-LLM.
  - Assumes fully observable, static environments.

  — [LaMMA-P](https://arxiv.org/html/2409.20560v2)
- **PIP-LLM** (arXiv 2510.22784, Oct 2025). Combines PDDL with integer programming for natural-language coordination of multi-robot teams. In its tests, the CoT, SMART-LLM and LaMMA-P baselines succeed only on the first task. — [PIP-LLM](https://arxiv.org/html/2510.22784)
- **LiP-LLM** (arXiv 2410.21040, Oct 2024). The LLM builds a dependency graph and linear programming does the allocation. A pure-LLM allocator "struggled with task allocation due to tracking limitations," while the LP version made fewer allocation errors; LP in principle scales to any number of robots. — [LiP-LLM](https://arxiv.org/pdf/2410.21040)
- **Automatic MILP model construction for MRTA and scheduling with LLMs** (arXiv 2503.13813, Mar 2025). The LLM writes the MILP formulation instead of the plan itself. — [arXiv 2503.13813](https://arxiv.org/pdf/2503.13813)

**MAPF with LLMs**
- **"Why Solving Multi-agent Path Finding with Large Language Model has not Succeeded Yet"** (Chen, Koenig, Dilkina; arXiv 2401.03630, Jan 2024).
  - LLMs handled the empty map but failed on the harder room and maze benchmark maps.
  - On the empty map, the one failure at 16 agents came from consecutive failures in a single step; all other failures came from using far more steps than needed.
  - Core argument: MAPF coordination is hard to separate from path planning, so a path-planner tool cannot simply be bolted on to reduce the reasoning load.

  — [arXiv 2401.03630](https://arxiv.org/html/2401.03630v2)
- **LLMDR** (arXiv 2503.00717, Mar 2025). An LLM analyses plans from a base (learned) MAPF model to detect and resolve deadlocks. The LLM plays a supervisory role over a classical or learned core, not the role of path planner. — [LLMDR](https://arxiv.org/pdf/2503.00717)
- Strong recent non-LLM warehouse MAPF work is the bar an LLM layer must add value over:
  - traffic-flow-optimised guide paths for lifelong MAPF — [AAAI 2023, arXiv 2308.11234](https://arxiv.org/html/2308.11234); [AAMAS 2026 follow-up](https://www.ifaamas.org/Proceedings/aamas2026/pdfs/IRBO1733.pdf)
  - RL-learned priority orders for prioritized planning in warehouses — [arXiv 2603.23838](https://arxiv.org/pdf/2603.23838)
  - traffic maps for anytime LaCAM* — [arXiv 2603.07891](https://arxiv.org/pdf/2603.07891)

**Surveys and warehouse-specific LLM work**
- **LLMs for Multi-Robot Systems: A Survey** (arXiv 2502.03814, Feb 2025, revised to v5). Groups the field into:
  - high-level task allocation
  - mid-level motion planning
  - low-level action generation
  - human intervention

  It discusses evaluations of LLM communication architectures on BoxNet, warehouse and BoxLift environments. — [Survey](https://arxiv.org/html/2502.03814v5)
- **Behavioral-cascade paper** (arXiv 2609.30523, 2026). Uses an LLM-powered multi-robot warehouse transport task (pickup and drop-off per robot) to study how manipulated claims spread. This highlights a security failure mode of LLM-coordinated fleets. — [arXiv 2609.30523](https://arxiv.org/pdf/2609.30523)
- **PortAgent** (arXiv 2512.14417, Dec 2025). LLM-driven vehicle dispatching agent for port terminals, the nearest logistics-dispatch analogue found. I could not confirm its method from the snippet. — [PortAgent](https://arxiv.org/pdf/2512.14417)
- **"It Takes Two to Tango"** (arXiv 2602.13999, 2026). Simulator for joint order scheduling plus MAPF in robotic warehouses, with heterogeneous AGVs. A possible benchmark or simulator for the target project. — [arXiv 2602.13999](https://arxiv.org/html/2602.13999)
- **SOAR** (arXiv 2605.03842, 2026). Real-time joint optimization of order allocation and robot scheduling in robotic mobile fulfillment systems. Non-LLM; an OR baseline. — [SOAR](https://arxiv.org/pdf/2605.03842)

### Inferences
- What the field has converged on matches the target project's layering: an LLM for high-level allocation and instructions, with classical or optimization planners for paths and conflicts. The target's novelty lies in (a) the grid-warehouse fleet setting at scale, (b) a small fine-tuned model rather than a prompted GPT-4, and (c) RL with simulator reward. None of the multi-robot planners above train the planner model.
- The MAPF-with-LLM negative result supports keeping MAPF classical and limiting the LLM to allocation, prioritization and high-level instructions.

### Gaps
- No paper found that evaluates an LLM allocator on a Kiva-style grid warehouse with tens to hundreds of robots against lifelong-MAPF throughput baselines. This appears to be open.
- Head-to-head numbers for SMART-LLM, RoCo, COHERENT and LaMMA-P on one benchmark were not available. COHERENT's Table II reportedly has some of them; not verified.
- No paper found that uses an LLM to generate MAPF heuristics or guidance (as opposed to deadlock detection).

## Q2. Fine-tuning LLMs for planning with verifiable rewards or simulator feedback

### Takeaway
The "SFT on solver outputs, then GRPO/PPO with verifier or simulator reward" recipe is now standard for PDDL planning (2025–2026) and is emerging for routing and combinatorial optimization. Reported recurring issues:
- RL gains saturate
- generalization gaps to new domains or larger instances
- the need for SFT before RL, because base models solve almost nothing

Only one or two papers apply RL with verifiable reward to multi-robot JSON planners.

### Cited Findings

**PDDL / Blocksworld**
- **SafeGen-LLM** (arXiv 2602.24235, Feb 2026). SFT, then GRPO, with a dense hierarchical reward built from VAL plan-validator checks. Fine-tunes Mistral-7B; untuned models solve almost none of the tasks. — [SafeGen-LLM](https://arxiv.org/pdf/2602.24235)
- **"On the Generalization Gap in LLM Planning: Tests and Verifier-Reward RL"** (2025/2026; ResearchGate listing). Runs GRPO with VAL as the reward. Reports that verifier-reward tuning saturates, and that Blocksworld performance collapses (to 4%) in some generalization variants. Seen only via a ResearchGate listing; verify against the original. — [ResearchGate](https://www.researchgate.net/publication/399962998_On_the_Generalization_Gap_in_LLM_Planning_Tests_and_Verifier-Reward_RL)
- **SLoSa** (arXiv 2610.28955, Oct 2026). Small, low-power, safe foundation models for robotic task planning. Uses a verifier-based reward machine in RL fine-tuning; Blocksworld is the hardest of its four PDDL domains. — [SLoSa](https://arxiv.org/pdf/2610.28955v1)
- **"Benefits and Pitfalls of RL for Language Model Planning: A Theoretical Perspective"** (arXiv 2509.22613; ICLR 2026). Theory paper on when RL helps planning versus SFT. — [arXiv 2509.22613](https://arxiv.org/pdf/2509.22613); [ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/file/01a8d63f9cb6dcbaa3092ccddd2075ac-Paper-Conference.pdf)
- **"Chasing Progress, Not Perfection"** (arXiv 2412.10675, Dec 2024). Among the end-to-end LLM planning strategies tested, RL with a longest-common-subsequence (partial-credit) reward worked best. This is relevant to reward shaping for the target. — [arXiv 2412.10675](https://arxiv.org/pdf/2412.10675)
- **Self-CriTeach** uses LLM-written PDDL domains as reward functions for RL — [project page](https://markli1hoshipu.github.io/Plan_LLM/). **Iterative Deployment** (Corrêa et al., 2025) improves LLM planning by re-training on validated plans from earlier deployments — [PDF](https://abcorrea.github.io/assets/pdf/correa-et-al-arxiv2025.pdf)
- Earlier baseline: Valmeekam et al. (arXiv 2305.15771, 2023) found that fine-tuning GPT-3 on Blocksworld gave only limited improvement (evaluated with VAL). — [arXiv 2305.15771](https://arxiv.org/pdf/2305.15771)

**Robotics / multi-robot**
- **"Collision- and Reachability-Aware Multi-Robot Control with Grounded LLM Planners"** (arXiv 2505.20573, May 2025). RL with verifiable rewards, using binary success from a robot control environment. The planner outputs JSON dictionaries keyed by robot name. — [arXiv 2505.20573](https://arxiv.org/pdf/2505.20573)
  - Relevance: high. It is the closest found match to the target's JSON-per-robot output with RL from the environment.
- **SmallPlan** (arXiv 2505.00831, May 2025). Small LMs for sequential high-level path planning. Training interleaves LLM-guided distillation (SFT) with PPO using a simulation task-level reward. Reaches performance competitive with GPT-4o. Single-robot. — [SmallPlan](https://arxiv.org/html/2505.00831v6)
  - Relevance: high on training recipe.
- **M^3P-R1** (arXiv 2609.18669, 2026). RL for an LLM that generates MIP code for multi-modal motion planning. — [arXiv 2609.18669](https://arxiv.org/pdf/2609.18669)
- **PRISM** (arXiv 2506.17486) distills on-device planners — [PRISM](https://arxiv.org/pdf/2506.17486). **Ro-SLM** (arXiv 2604.10929) fine-tunes an 8B onboard model with an LLM-as-reward — [Ro-SLM](https://arxiv.org/html/2604.10929v1). **Proxy-tuning thesis** (Dartmouth) fine-tunes a 13B model on simulator-derived JSON multi-task plans — [thesis](https://digitalcommons.dartmouth.edu/cgi/viewcontent.cgi?article=1253&context=masters_theses)

**Combinatorial optimization / scheduling / routing**
- **FOARL, "LLMs as End-to-end Combinatorial Optimization Solvers"** (arXiv 2509.16865, Sept 2025). GRPO with a feasibility reward plus an optimality reward, on TSP, orienteering, CVRP and others. GRPO avoids a separate critic. — [arXiv 2509.16865](https://arxiv.org/pdf/2509.16865)
  - Relevance: high. Its reward design (feasibility plus optimality) maps directly to the target's simulator reward. Optimality-gap numbers not retrieved.
- **Starjob** (arXiv 2503.01877, Mar 2025; LM4Plan @ AAAI 2025).
  - Data: 130k job-shop instances, with OR-Tools solutions (300 s cap) as SFT targets.
  - Model: Llama-3.1-8B, 4-bit, RsLoRA.
  - Result: beats all priority dispatching rules on Taillard and DMU (gaps below 45%) and some neural baselines.
  - Not compared against OR-Tools itself; the authors say they did not aim to beat specialized schedulers.

  — [Starjob](https://arxiv.org/html/2503.01877v1); [OpenReview version](https://openreview.net/pdf/3b6db4b4525e4bf9015cd360bcfdab395a8624f7.pdf)
  - Relevance: high. It is the "SFT on solver-generated plans" precedent.
- **Constraint injection for LLM VRP modeling** (arXiv 2606.04816, June 2026). SFT, then GRPO with solver-execution rewards. Filters to prompts where rollouts disagree, leaving 716 prompts. Reports 93.00% Pass@1 on VRPBench. The model generates optimization models, not routes. — [arXiv 2606.04816](https://arxiv.org/html/2606.04816)
- **RFTHGS** (ICLR 2026). RL-fine-tunes a small LLM to write crossover operators for Hybrid Genetic Search on CVRP, with a curriculum reward: compiles, then executes, then improves. The generated operators beat expert-designed ones. — [ICLR 2026 PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b54532b0e57eb963b19e00583376cda3-Paper-Conference.pdf)
- **ACCORD** (arXiv 2506.11052) does constraint-satisfying autoregressive generation for CO and routing — [ACCORD](https://arxiv.org/pdf/2506.11052). **SCHEDBench** (arXiv 2608.00991) benchmarks LLM constraint faithfulness in natural-language scheduling — [SCHEDBench](https://arxiv.org/pdf/2608.00991). **LLMs in Operations Research survey** (arXiv 2509.18180) — [survey](https://arxiv.org/pdf/2509.18180)

### Inferences
- The target's recipe (SFT on solver plans, then RL with simulator reward) has direct precedents:
  - Starjob for the SFT step
  - SafeGen-LLM and the constraint-injection paper for SFT then GRPO
  - SmallPlan for SFT/distillation then PPO with simulator reward

  None of these applies it to multi-robot warehouse allocation, so the combination appears novel.
- The literature points to dense or partial-credit rewards (LCS, hierarchical VAL, feasibility plus optimality), SFT warm-start before RL, and filtering for prompts with reward variance. Expect RL gains to saturate and generalization to larger instances (more robots or orders) to be the main risk.

### Gaps
- Exact optimality gaps for FOARL versus LKH/OR-Tools were not retrieved, because arXiv was not fetchable.
- No scheduling-specific GRPO paper (for example JSSP with GRPO) found in this pass.

## Q3. Do LLMs beat or approach classical/OR solvers? Latency, scale and failure modes

### Takeaway
No evidence was found that an LLM, used end to end, beats classical solvers on allocation, scheduling or MAPF. Fine-tuned LLMs beat simple dispatching rules (Starjob) and prompted LLMs, but trail exact or specialized solvers. Hybrids that delegate the combinatorics to PDDL, LP or MILP win consistently.

Common failure modes:
- infeasible plans
- allocation and tracking errors
- excess steps
- degradation as task, agent or map complexity grows

### Cited Findings
- **Plain LLMs often cannot produce feasible plans** where a planner-backed LLM finds optimal ones (LLM+P, 2023). — [LLM+P](https://huggingface.co/papers/2304.11477)
- **MAPF**: LLM failures are mostly inefficiency (too many steps), plus total failure on room and maze maps. — [arXiv 2401.03630](https://arxiv.org/html/2401.03630v2)
- **Scaling with task count**: SMART-LLM falls to 19% success in the 4-4-line setting. — [arXiv 2602.09472](https://arxiv.org/html/2602.09472)
- **Complexity**: SMART-LLM scores 0.20 vs LaMMA-P's 0.77 on Complex tasks. — [LaMMA-P](https://arxiv.org/html/2409.20560v2)
- **PIP-LLM** found that CoT, SMART-LLM and LaMMA-P succeed only on its first task. — [PIP-LLM](https://arxiv.org/html/2510.22784)
- **Allocation errors**: LLM allocators make tracking and allocation errors that LP avoids. — [LiP-LLM](https://arxiv.org/pdf/2410.21040)
- **Collisions** remain a key failure even with LLM dialogue planners (RoCo/MeCo, Pack Grocery). — [MeCo](https://arxiv.org/pdf/2601.20577)
- **Fine-tuned 8B scheduler vs rules**: beats priority dispatching rules (gap below 45% on Taillard/DMU), but was not shown to match OR-Tools. — [Starjob](https://arxiv.org/html/2503.01877v1)
- **Generalization collapse** of verifier-RL-tuned planners on Blocksworld variants (down to 4%). — [ResearchGate listing](https://www.researchgate.net/publication/399962998_On_the_Generalization_Gap_in_LLM_Planning_Tests_and_Verifier-Reward_RL)
- **Unreviewed benchmark repo** (hetero-mrta-llm). Compares LLM planners with MILP, Hungarian and auction allocation, using a plan validator. In its own results, iterated Hungarian missed a deadline in 2 of 26 scenarios, and MILP time grew from milliseconds to tens of seconds on larger instances. — [GitHub hetero-mrta-llm](https://github.com/Ayan-Shahid/hetero-mrta-llm)
- **Classical baselines also have limits**:
  - Hungarian handles only one-to-one assignment, without heterogeneity or dependencies; MILP faces scalability limits on large teams. — [arXiv 2512.02810](https://arxiv.org/pdf/2512.02810)
  - Greedy and Hungarian task allocation can deadlock in very large teams without conflict resolution. — [arXiv 2506.07293](https://arxiv.org/pdf/2506.07293)
  - Non-LLM RL allocation (RTAW, 2022) has been shown with up to 1000 warehouse robots, a scale no LLM planner has approached. — [RTAW](https://arxiv.org/abs/2209.05738)
- **Security/robustness**: in an LLM-powered warehouse fleet, manipulated claims can cascade across robots. — [arXiv 2609.30523](https://arxiv.org/pdf/2609.30523)

### Inferences
- The defensible positioning for the target is "LLM adds flexibility (natural-language goals, exceptions, heterogeneous constraints) and approaches solver quality at low latency." Claiming "beats OR" is not supported by the evidence.
- The target should report against at least two baselines: (a) the solver it was distilled from, with the LLM's optimality gap, and (b) Hungarian or greedy plus lifelong-MAPF throughput. It should also report invalid-JSON and invalid-action rates as a function of robot count.
- Small fine-tuned models may help on latency compared with GPT-4-class prompting.

### Gaps
- No quantitative latency figures (ms per decision) for LLM fleet planners were found in this pass.
- No study systematically plots LLM allocation quality against robot count beyond about 10 robots.

## Q4. Industry and startup use of LLMs for warehouse orchestration

### Takeaway
Industry fleet orchestration at scale uses non-language foundation models or classical optimization (Amazon DeepFleet). LLMs appear mainly as natural-language copilots or chat interfaces on top of fleet managers or WMS (SEER M4 Copilot, research RAG assistants). No funded startup was found whose core product is an LLM that issues fleet instructions directly.

### Cited Findings
- **Amazon DeepFleet** (announced around July 2025, alongside Amazon's millionth robot).
  - A generative-AI foundation model trained on Amazon's internal inventory-movement data, using AWS SageMaker.
  - Coordinates robot movement and is expected to improve fleet travel time by about 10%; Amazon presented the 10% as an estimate.
  - Described as "an intelligent traffic management system."
  - A Forrester analyst noted it is a foundation model that is not a language model.

  — [About Amazon](https://www.aboutamazon.com/news/operations/amazon-million-robots-ai-foundation-model?utm_); [TechTarget](https://www.techtarget.com/searchenterpriseai/news/366626747/Amazon-foundation-model-for-robots-shows-whats-possible); [Digital Commerce 360](https://www.digitalcommerce360.com/2025/07/03/amazon-deepfleet-ai-model-for-robotics/)
  - Relevance: medium. It validates learned fleet-level coordination, but uses a different model class.
- **SEER M4 robot fleet management system**. Markets an LLM-based copilot for scheduling and order tracking in plain language. Vendor claims only. — [SEER M4](https://m4.seer-group.com/en)
- **Sensors 2025 paper** (MDPI, 25(9):2696). Combines AI-driven fleet optimization, mixed reality, and an LLM (RAG) assistant for warehouse and fleet managers. — [MDPI Sensors](https://www.mdpi.com/1424-8220/25/9/2696)
- **USPTO patent "Technologies for generative AI for warehouse picking"** (US 12472637). Describes an LLM fine-tuned on robotics and warehouse semantics that converts queries into templates. — [USPTO PDF](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12472637)
- **Tutor Intelligence** raised $34M in December 2025 for AI-powered warehouse robots. These are mainly manipulation robots, not an LLM fleet layer. — [SiliconANGLE](https://siliconangle.com/2025/12/01/tutor-intelligence-raises-34m-scale-fleet-ai-powered-warehouse-robots/)
- **Hobbyist and blog examples** of LLM-driven fleet coordination or governance exist (for example, agentgateway for governing an LLM-driven robot fleet), but they are not production evidence. — [webofmike blog](https://webofmike.com/llm-robot-fleet-agentgateway/); [robocloud blog](https://robocloud-dashboard.vercel.app/learn/blog/robot-fleet-llm-coordination)

### Inferences
- Commercial practice keeps the LLM away from the real-time control loop: either as an interface layer, or with non-LLM learned models for traffic. A product framed as "LLM issues structured instructions, classical MAPF executes" sits between these two and is not clearly occupied by a known vendor.

### Gaps
- Could not verify the LLM features of major WES/fleet vendors (Locus, GreyOrange, Geek+, Ocado, Symbotic, AutoStore) in this pass. A targeted vendor search is needed.
- DeepFleet's architecture details (beyond press releases) and any real measured gains, as opposed to the 10% estimate, were not found.
