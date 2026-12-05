# Open-Source Warehouse and Multi-Robot Simulators / RL Environments

Researched 2026-12-05. Notes on access: arxiv.org, leagueofrobotrunners.org and instadeepai.github.io could not be fetched from this session (blocked by the network allowlist). Facts about those sources come from search-result snippets or mirrors (ar5iv, GitHub, mailing lists). GitHub star counts were read from GitHub pages on 2026-12-05. The pages showed no commit dates and empty "Releases" sections, so "last commit" dates are mostly unknown (see Gaps).

## Q1. RWARE (robotic-warehouse, Papoudakis et al.): features, limitations, maintenance, benchmark results

### Takeaway
RWARE is the standard small-scale MARL warehouse benchmark (MIT license, Gymnasium API, about 450 stars). It models shelf pickup and delivery to goal stations with a request queue. It has no explicit task-assignment layer, no batteries, no docks beyond goal cells, and very sparse rewards. It is a good template to fork for a 2D grid prototype. It is not a task-assignment benchmark as shipped.

### Cited Findings
- **What it is:** robots pick up requested shelves, carry them to workstations (goals) where humans access the contents, then return them to empty shelf locations — [GitHub semitable/robotic-warehouse](https://github.com/semitable/robotic-warehouse)
- **Movement rules:** robots can drive under shelves when unloaded, but must use corridors when carrying one — [GitHub](https://github.com/semitable/robotic-warehouse)
- **Request queue:** R shelves are requested at any time. When one is delivered, a new shelf is sampled uniformly and added. R defaults to N (number of agents); "easy" sets R=2N and "hard" sets R=N/2 — [GitHub](https://github.com/semitable/robotic-warehouse)
- **Actions:** turn left, turn right, forward, load/unload. The README example shows `Discrete(5)`, which suggests a no-op is included (the README is inconsistent) — [GitHub](https://github.com/semitable/robotic-warehouse)
- **Observations:** partial observability through a configurable square window (default 3x3) centred on each agent — [GitHub](https://github.com/semitable/robotic-warehouse)
- **Collisions:** resolved with priority to the agent that would block others; otherwise the choice is arbitrary — [GitHub](https://github.com/semitable/robotic-warehouse)
- **Reward:** +1 per requested shelf delivered. The README itself calls rewards very sparse — [GitHub](https://github.com/semitable/robotic-warehouse)
- **Sizes:** presets tiny 10x11, small 10x20, medium 16x20, large 16x29. Registered IDs look like `rware-tiny-2ag-v2` with optional `-easy`/`-hard`. Custom layouts can be given as strings (`x` = shelf, `g` = goal), with `sensor_range` and `request_queue_size` options — [GitHub](https://github.com/semitable/robotic-warehouse)
- **API:** migrated from deprecated gym 0.21 to Gymnasium (`reset(seed)` returns `(obs, info)`; `step` returns `obs, rewards, done, truncated, info`). Users of the old API are pointed to v1.0.3 — [GitHub](https://github.com/semitable/robotic-warehouse)
- **License and activity:** MIT. 448 stars, 104 forks, 14 open issues, 2 open PRs, 198 commits. No GitHub releases are listed — [GitHub](https://github.com/semitable/robotic-warehouse)
- **Origin paper:** RWARE and Level-Based Foraging were introduced in "Benchmarking Multi-Agent Deep Reinforcement Learning Algorithms in Cooperative Tasks" (Papoudakis et al., arXiv 2006.07869, NeurIPS 2021 Datasets & Benchmarks track). The paper compares independent learning, centralised policy gradient (e.g., MAPPO, MAA2C) and value decomposition (e.g., QMIX, VDN) — [ar5iv 2006.07869](https://ar5iv.labs.arxiv.org/html/2006.07869); [NeurIPS D&B PDF](https://datasets-benchmarks-proceedings.neurips.cc/paper/2021/file/a8baa56554f96369ab93e4f3bb068c22-Paper-round1.pdf)
- **EPyMARL:** the companion codebase. Its README gives an RWARE QMIX run with `env_args.key="rware:rware-tiny-2ag-v1"` — [GitHub uoe-agents/epymarl](https://github.com/uoe-agents/epymarl)
- **Later benchmark (PyMARLzoo+, 2025):** a secondary summary says MAPPO is strong on warehouse tasks and that QPLEX, MAPPO and MAA2C are robust across cooperative tasks — [arXiv 2502.04773](https://www.arxiv.org/pdf/2502.04773) (snippet only; not verified against the figures)
- **JAX port:** Jumanji ships a JAX re-implementation, `RobotWarehouse-v0`. Defaults are 4 agents, sensor range 1, 2 shelf rows, 3 shelf columns, column height 8, request queue 8, with a global shared reward equal to shelves delivered per step — [Jumanji docs via search snippet](https://instadeepai.github.io/jumanji/environments/robot_warehouse)
- **Jumanji collision rule:** a paper notes that Jumanji's version terminates the episode on any agent collision instead of resolving the conflict — [search snippet, arXiv 2505.06771 / related](https://arxiv.org/pdf/2505.06771v1)

### Inferences
- Relevance to this project: RWARE has fixed shelf-to-goal semantics and learns low-level movement end to end. The project instead wants a learned assigner on top of classical path planning, so RWARE's grid, layout parser and request queue are reusable. The action space would need replacing with "assign task k to robot i", and an A* or MAPF planner would have to drive movement.
- Sparse reward and small maps (about 30x16 max) mean RWARE results do not show scalability to fleets of 50 or more robots.
- Termination on collision in the Jumanji port makes it a different task from the original. Results from the two are not directly comparable.

### Gaps
- I did not retrieve exact numeric RWARE returns per algorithm from the Papoudakis et al. tables (arXiv was blocked). From memory, which is unverified: in the original paper, MAPPO/IPPO-style on-policy methods did best on RWARE and value-decomposition methods struggled on the sparse-reward variants.
- The last commit date of robotic-warehouse could not be read. The "v2" environment IDs in the README suggest a version bump after the Gymnasium migration, but I could not date it.

## Q2. Grid MAPF / lifelong MAPF / task-assignment environments (POGEMA, League of Robot Runners, Flatland, MovingAI, RHCR, MAPF-LNS, MAPD)

### Takeaway
For "learned task assignment over classical path planning", the **League of Robot Runners (LoRR) Start-Kit** is the closest match. It is a C++ simulator (MIT) with Python bindings and a dedicated *task scheduling track*: teams decide which robot does which task and when, on warehouse/sortation maps with lifelong task streams. **POGEMA** (MIT, Gymnasium/PettingZoo, very fast) is the best-maintained RL-native grid MAPF/LMAPF environment, but it targets pathfinding, not assignment. RHCR and MAPF-LNS(2) are strong classical lifelong/one-shot planners, but they use a non-commercial USC Research License.

### Cited Findings
**League of Robot Runners (LoRR)**
- **Organizers:** chaired by Daniel Harabor and Sven Koenig. The 2024 edition released its Start-Kit on 4 Oct 2024. The main round ran 15 Nov 2024 to 16 Feb 2025, winners were announced 2 Mar 2025, and the task scheduling track carried a $2,500 prize — [UCI ICS news](https://ics.uci.edu/2024/10/23/register-now-for-the-league-of-robot-runners-competition/); [CFP 2024 mailing list](https://lists.cs.umbc.edu/pipermail/agents/Week-of-Mon-20241216/014893.html)
- **Scheduling track:** teams decide which robot completes which task and when. Score is completed tasks relative to the best team — [UCI ICS](https://ics.uci.edu/2024/10/23/register-now-for-the-league-of-robot-runners-competition/) (summarized via search)
- **2026 edition:** Start-Kit released 18 Mar 2026, main round 14 Apr to 22 Jul 2026, Start-Kit v3.1.0 — [2nd CFP 2026, ai-robotics Google group](https://groups.google.com/g/ai-robotics/c/jRr-fuYxt0E)
- **Start-Kit repo:** C++ core built with CMake, Boost ≥1.49 and pybind11 ≥3.0.1, Python ≥3.11, with Python interface docs (`Python_Interface.md`). Runs as `./build/lifelong --inputFile ...`. Includes an `upgrade_start_kit.sh` and a separate PlanViz visualiser. MIT license, 41 stars, 33 forks. Windows users are directed to WSL — [GitHub MAPF-Competition/Start-Kit](https://github.com/MAPF-Competition/Start-Kit)
- **Design paper:** "The League of Robot Runners: Competition Goals, Designs, and Implementation" (Chan et al., ICAPS 2024) — [publication page](https://shchan13.github.io/publications/ChanICAPS24)

**POGEMA**
- **Scope:** Partially Observable MAPF. Agents get local observations, move in 4 directions or wait, and do not share information. Integrations: Gymnasium (single-agent), PettingZoo (`pogema[pettingzoo]`), PyMARL, SampleFactory. MIT license, 307 stars. The README says Pogema 2.0 is in progress, the PyPI package is older, and installing from GitHub is recommended — [GitHub Cognitive-AI-Systems/pogema](https://github.com/Cognitive-AI-Systems/pogema)
- **Benchmark platform paper (ICLR 2025):** over 3 million observations per second on a 64-core CPU. Covers lifelong MAPF, where agents get a new goal immediately on reaching the current one — [ICLR 2025 PDF](https://proceedings.iclr.cc/paper_files/paper/2025/file/10d19888a94f390e58f922ab3937e1cb-Paper-Conference.pdf); [arXiv 2407.14931](https://arxiv.org/html/2407.14931v3)
- **Ecosystem:** baselines and evaluation live in pogema-benchmark. MAPF-GPT (an imitation-learning transformer for MAPF) is evaluated on POGEMA, including lifelong MAPF in zero-shot and fine-tuned settings — [GitHub pogema](https://github.com/Cognitive-AI-Systems/pogema); [MAPF-GPT arXiv 2409.00134](https://arxiv.org/pdf/2409.00134)

**Flatland**
- **What it is:** a grid-world railway vehicle-rescheduling MARL environment from SBB, Deutsche Bahn, SNCF, AIcrowd and community contributors. The latest PyPI version is flatland-rl 4.1.0 (release date not shown). It had a NeurIPS 2020 benchmark — [PyPI flatland-rl](https://pypi.org/project/flatland-rl); [arXiv 2012.05893](https://arxiv.org/pdf/2012.05893)
- **Activity:** still active in 2025, with a FOSDEM 2025 talk by the Flatland Association — [FOSDEM 2025 slides](https://fosdem.org/2025/events/attachments/fosdem-2025-5890-the-flatland-framework-enabling-machine-learning-research-for-railway-rescheduling-and-beyond/slides/237607/FOSDEM_Fl_GoMCmbG.pdf)

**MovingAI MAPF benchmark**
- **Contents:** 33 maps from 6 grid domain types, including synthetic "warehouse" maps, e.g., warehouse-10-20-10-2-1 (161x63) and warehouse-20-40-10-2-2 (340x164). Map and scenario files are downloadable from movingai.com — [Stern et al. 2019, arXiv 1906.08291](https://ar5iv.labs.arxiv.org/html/1906.08291); [MAPF survey 2505.19219](https://arxiv.org/pdf/2505.19219)

**RHCR (Rolling-Horizon Collision Resolution)**
- **Method:** lifelong MAPF that calls a windowed MAPF solver (WHCA, ECBS or PBS) every h steps, resolving collisions for the next w ≥ h steps. Ships sorting-center and Kiva-style warehouse maps. C++/CMake/Boost. **USC Research License** (non-commercial) — [GitHub Jiaoyang-Li/RHCR](https://www.github.com/Jiaoyang-Li/RHCR)
- **Paper:** AAAI 2021, "Lifelong MAPF in Large-Scale Warehouses" (Li, Tinka, Kiesel, Durham, Kumar, Koenig; co-authors include Amazon Robotics staff). It handles up to 1,000 agents on simulated warehouse instances — [AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/17344); [CMU RI](https://ri.cmu.edu/publications/lifelong-multi-agent-path-finding-in-large-scale-warehouses)
- **Later work:** a 2026 preprint, "Lifelong LaCAM with Local Guidance", says RHCR degrades sharply in dense settings. Its code is at github.com/allegorywrite/lllg — [arXiv 2605.16855](https://arxiv.org/pdf/2605.16855)

**MAPF-LNS / MAPF-LNS2**
- **Code:** anytime MAPF via large neighborhood search ([GitHub Jiaoyang-Li/MAPF-LNS](https://github.com/Jiaoyang-Li/MAPF-LNS)) and MAPF-LNS2 (fast repair, AAAI 2022). A mirror states the USC Research License — [GitHub whaozhai/mapf-lns2 mirror](https://github.com/whaozhai/mapf-lns2); [AAAI 2022](https://ojs.aaai.org/index.php/AAAI/article/view/21266/21015)

**MAPD (Multi-Agent Pickup and Delivery)**
- **Origin:** introduced by Ma, Li, Kumar and Koenig (AAMAS 2017) with Token Passing (TP) and TP with Task Swaps (TPTS), evaluated in a simulated warehouse. A kinematic-constraints extension followed at AAAI 2019 — [arXiv 1705.10868](https://arxiv.org/pdf/1705.10868); [AAAI 2019](https://ojs.aaai.org/index.php/AAAI/article/view/4759)

### Inferences
- The LoRR Start-Kit already separates a scheduler (task assignment) from a planner (pathing) behind a standard interface. That is almost exactly this project's architecture, so it is the most direct reuse target if C++ with Python bindings is acceptable. A Gymnasium wrapper around the Python scheduler interface would be needed for RL. The Start-Kit is not natively Gymnasium.
- POGEMA is the fastest RL-native grid environment found here, but it gives each agent its own goal. Task assignment would have to be layered on top, e.g., by overriding the goal generator in lifelong mode.
- The USC Research License on RHCR and MAPF-LNS is fine for hobby or academic use but blocks commercial reuse. LoRR (MIT), POGEMA (MIT) and RWARE (MIT) avoid this.
- Flatland is a different domain (rail, with fixed track topology). It is useful as a reference for scheduling-plus-routing MARL design, but is not directly reusable.

### Gaps
- The exact LoRR scheduler API (function signatures, time limits per step, task "errands" format) could not be confirmed because leagueofrobotrunners.org was blocked. Unverified recollection: from 2024 on, tasks are sequences of errand locations, and the scheduler and planner each get per-tick time budgets.
- LoRR 2024 and 2026 winners and their methods (learned vs heuristic schedulers) were not found.
- No maintained open-source MAPD/token-passing simulator repository was located by search.
- POGEMA's last commit date was not visible, and Pogema 2.0 status is unconfirmed.

## Q3. JAX / vectorized MARL environments (Jumanji, JaxMARL, VMAS, MARBLER / JaxRobotarium, Overcooked)

### Takeaway
For raw RL training speed on GPU, JAX environments win. **Jumanji's RobotWarehouse** (Apache-2.0, about 880 stars) is a JIT-able RWARE. **JaxRobotarium** reports trajectory simulation up to 150x faster and training up to 20x faster than CPU-based MARBLER. **VMAS** (GPL-3.0, PyTorch-vectorized 2D physics) scales to tens of thousands of parallel environments and is the natural step toward "simple physics", but it has no warehouse scenario. No JaxMARL-native warehouse environment was found.

### Cited Findings
- **Jumanji:** Apache-2.0, 878 stars. Lists 22 environments in text but 24 in its table, including RobotWarehouse, Connector, CVRP, MultiCVRP, Cleaner, Level-Based Foraging and Search-and-Rescue. Its speed claims rest on jit, vmap and pmap, with no numbers in the README — [GitHub instadeepai/jumanji](https://github.com/instadeepai/jumanji)
- **JAX RWARE location:** JAX-based work lists RWARE (Jumanji) separately from SMAX and MPE (JaxMARL), so the JAX RWARE lives in Jumanji, not JaxMARL — [search summary; JaxRobotarium arXiv 2505.06771](https://arxiv.org/html/2505.06771v3)
- **VMAS:** vectorized 2D physics simulator in PyTorch from the Prorok lab, Cambridge. GPL-3.0, 635 stars. Wrappers for Gymnasium (incl. vectorized), gym, RLlib, TorchRL and BenchMARL; PettingZoo is not mentioned. Scenarios include `transport` and `reverse_transport` (push packages to a goal), with no warehouse scenario. Claims to scale to tens of thousands of parallel environments — [GitHub proroklab/VectorizedMultiAgentSimulator](https://github.com/proroklab/VectorizedMultiAgentSimulator); [paper arXiv 2207.03530](https://arxiv.org/pdf/2207.03530)
- **MARBLER:** Robotarium-based MARL framework that runs only on CPU without parallelization. JaxRobotarium is its JAX successor (GT-STAR Lab): up to 150x faster trajectory simulation, up to 20x faster training, 8 coordination scenarios, sim-to-real deployment on the Robotarium, and works with JaxMARL. It brings RWARE-like and LBF-like tasks into a robotics setting — [JaxRobotarium arXiv](https://arxiv.org/html/2505.06771v3); [GT STAR lab page](https://star-lab.cc.gatech.edu/papers/jain-jaxrobotarium); code at github.com/GT-STAR-Lab/JaxRobotarium
- **CAMAR (2025):** "Continuous Actions Multi-Agent Routing", a newer benchmark for continuous-action multi-agent routing — [arXiv 2508.12845](https://arxiv.org/html/2508.12845v2) (title only; details not retrieved)
- **Related work:** "Scalable MARL for Warehouse Logistics with Robotic and Human Co-Workers" studies warehouse order picking with MARL — [arXiv 2212.11498](https://arxiv.org/html/2212.11498v3) (title only)

### Inferences
- Jumanji RobotWarehouse is the fastest route to large-batch RL on an RWARE-like grid. Its collision-terminates rule and fixed shelf semantics would need modifying for a task-assignment formulation, but Jumanji's generator pattern makes custom layouts straightforward.
- JaxMARL includes Overcooked (JAX port) for coordination studies. This is from background knowledge and was not verified this session. Overcooked is a coordination analogue only and is low relevance for a warehouse fleet.
- VMAS's GPL-3.0 license is viral. Forking it obliges releasing derivatives under the GPL, which matters if the project ever goes commercial.

### Gaps
- No independent steps-per-second benchmarks comparing Jumanji RobotWarehouse against the original RWARE were found.
- JaxMARL's current environment list, license and stars were not fetched. Unverified recollection: Apache-2.0, with environments MPE, SMAX, Overcooked, Hanabi, STORM, Coin Game, Switch Riddle and others, and no warehouse environment.
- The JaxRobotarium license was not confirmed.

## Q4. Physics / 3D simulators (Isaac Sim / Isaac Lab, Gazebo / ROS 2 warehouse worlds, Open-RMF, Webots, CoppeliaSim)

### Takeaway
For a later physics stage, **Open-RMF** (ROS 2) is the only open-source option found with built-in multi-robot *task allocation* (`rmf_task::TaskPlanner`) and simulated delivery/patrol dispatch demos. It is a good stage-2 integration target where a learned allocator could replace or augment the RMF bidding system. **Isaac Sim** offers photoreal warehouse scenes and NVIDIA's "Mega" multi-AMR blueprint (with cuOpt routing) but is heavy. The **AWS RoboMaker small warehouse world** (MIT-0) is a single static Gazebo world for ROS 2. It is aging, and AWS RoboMaker itself was discontinued in Sep 2025.

### Cited Findings
- **Open-RMF `rmf_task`:** the TaskPlanner API "solves the problem of optimal allocation of tasks among available robots". Tasks can be assigned to a specific robot or auto-allocated. The fleet adapter supports tasks defined as sequences of phases — [GitHub open-rmf/rmf_task](https://github.com/open-rmf/rmf_task)
- **Open-RMF demos:** `rmf_demos` offers `dispatch_patrol` and `dispatch_delivery` CLI tasks in simulation — [GitHub rmf_demos](https://github.com/xiyuoh/rmf_demos); [ROS index rmf_fleet_adapter](https://index.ros.org/p/rmf_fleet_adapter/)
- **Open-RMF known issue:** an April 2025 forum report says the fleet adapter appears to ignore bids for auto-dispatched patrol tasks — [Open Robotics Discourse](https://discourse.openrobotics.org/t/robot-fleet-adapter-does-not-submit-bid-when-submitting-automatic-dispatch-type-from-rmf-dashboard-673/44543.md)
- **Open-RMF example build:** a June 2025 student project built an Open-RMF multi-robot system on TurtleBot3s (sim and hardware) using a Free Fleet-based adapter — [project report PDF](https://jerinpeter.github.io/assets/images/projects/tb3_rmf_multirobotnav/Final_Project_Report.pdf)
- **AWS RoboMaker small warehouse world:** ROS package for warehouse and logistics robot testing. MIT-0, version 1.0.5. Launch with `ros2 launch aws_robomaker_small_warehouse_world small_warehouse.launch.py`. Packaged docs exist for Humble, Jazzy and Rolling. The older README cites Gazebo 7/9 testing — [docs.ros.org Jazzy](https://docs.ros.org/en/jazzy/p/aws_robomaker_small_warehouse_world); [GitHub aws-robotics](https://github.com/aws-robotics/aws-robomaker-small-warehouse-world)
- **AWS RoboMaker retirement:** AWS discontinued RoboMaker support on 10 Sep 2025 — [AWS RoboMaker docs](https://docs.aws.amazon.com/en_us/robomaker/latest/dg/run-hello-world-ros-2.html) (via search summary)
- **NVIDIA Mega blueprint:** runs a sample warehouse with multiple AMRs, combining AMR "brains", physics-based world simulation and sensor simulation — [build.nvidia.com Mega blueprint](https://build.nvidia.com/nvidia/mega-multi-robot-fleets-for-industrial-automation/blueprintcard)
- **NVIDIA GTC demo:** a digital twin of a 100,000 sq ft warehouse, with routing via cuOpt and fleet coordination via Isaac Mission Control — [NVIDIA blog](https://blogs.nvidia.com/blog/ai-digital-twins-industrial-automation-demo)
- **Isaac Lab:** NVIDIA describes it as an open-source, modular robot-learning framework built on Isaac Sim. An Isaac Sim paper (2026) covers GPU-accelerated scalable simulation — [arXiv 2606.03551](https://arxiv.org/pdf/2606.03551)
- **Isaac Sim in research:** a 2026 study used Isaac Sim with a Nova Carter AMR in a warehouse scene for human-awareness research — [arXiv 2604.18627](https://arxiv.org/pdf/2604.18627)
- **WareRover (2026 preprint):** a warehouse simulation platform with order streams and failure injection. It argues that existing platforms lack warehouse semantics such as order scheduling, multi-stage tasks and structured storage layouts — [arXiv 2602.13999](https://www.arxiv.org/pdf/2602.13999) (snippet only; code and license not verified)

### Inferences
- A practical staged path is (1) grid environment, then (2) Open-RMF plus Gazebo, swapping RMF's task allocator for the learned model. That keeps classical path planning (RMF traffic schedule) and uses its existing phases model for pickup/dropoff tasks.
- Isaac Sim and Isaac Lab are best suited to perception and manipulation RL with many parallel GPU environments. They are overkill for fleet-level assignment, where planning-level abstraction dominates.
- WareRover may be the most directly relevant 3D/warehouse-semantic platform if its code is public. It is worth checking manually.

### Gaps
- Licenses and versions for Webots (believed Apache-2.0), CoppeliaSim (free educational license, commercial license required otherwise), Isaac Lab (believed BSD-3-Clause) and Isaac Sim (NVIDIA license; parts open-sourced in 2025) were not verified this session. All are from background knowledge.
- I found no evidence of multi-robot warehouse RL benchmarks shipped with Webots or CoppeliaSim.
- WareRover's code availability and license are unknown (arXiv blocked).
- Open-RMF's current release (e.g., Jazzy/Kilted) and battery/charging task support were not verified. Unverified recollection: rmf_task models battery drain and automatic charging tasks in its planner.

## Q5. Which are fastest for RL training, and which support pickup-and-delivery task streams? (catalog summary)

### Takeaway
Fastest: JAX environments (Jumanji RobotWarehouse, JaxRobotarium), then VMAS (PyTorch-vectorized), then POGEMA (CPU, millions of observations per second), then pure-Python RWARE and Flatland. Pickup-and-delivery or task streams: RWARE (shelf request queue), Jumanji RobotWarehouse, LoRR Start-Kit (lifelong task stream plus explicit scheduling track), RHCR (lifelong warehouse goals), Open-RMF (delivery tasks with allocation) and WareRover (order streams). None of the RL-native ones model batteries or docks out of the box. Only Open-RMF does, and that is unverified.

### Cited Findings (catalog)
| Env | License | Lang/API | Models | Speed | Activity (2026-12) | Reuse for project |
|---|---|---|---|---|---|---|
| RWARE | MIT | Python, Gymnasium | shelf pickup to goal, request queue, partial obs | CPU, single env | 448 stars, no releases tagged | Fork layout and queue; replace actions with assignment — [GitHub](https://github.com/semitable/robotic-warehouse) |
| Jumanji RobotWarehouse | Apache-2.0 | JAX | same as RWARE; collision terminates episode | jit/vmap/pmap (no figures) | 878 stars (repo) | Fast RL baseline — [GitHub](https://github.com/instadeepai/jumanji) |
| LoRR Start-Kit | MIT | C++ plus pybind11 Python | lifelong MAPF plus task scheduling track | C++ | v3.1.0 for 2026 edition; 41 stars | Closest architectural match (scheduler/planner split) — [GitHub](https://github.com/MAPF-Competition/Start-Kit); [2026 CFP](https://groups.google.com/g/ai-robotics/c/jRr-fuYxt0E) |
| POGEMA | MIT | Python, Gymnasium, PettingZoo, PyMARL, SampleFactory | PO-MAPF, lifelong MAPF | >3M obs/s on 64 cores | 307 stars; 2.0 in progress | Pathing layer or learned-planner baseline — [GitHub](https://github.com/Cognitive-AI-Systems/pogema); [ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/file/10d19888a94f390e58f922ab3937e1cb-Paper-Conference.pdf) |
| RHCR | USC Research (non-commercial) | C++ | lifelong MAPF in Kiva/sorting warehouses | up to 1,000 agents | academic code | Classical planner baseline — [GitHub](https://www.github.com/Jiaoyang-Li/RHCR) |
| MAPF-LNS / LNS2 | USC Research | C++ | one-shot MAPF | anytime | academic code | Planner component — [GitHub](https://github.com/Jiaoyang-Li/MAPF-LNS) |
| MovingAI benchmark | maps (free download) | files | warehouse maps up to 340x164 | n/a | standard | Map source — [Stern et al.](https://ar5iv.labs.arxiv.org/html/1906.08291) |
| Flatland | open source (license not verified) | Python | rail rescheduling | CPU | v4.1.0 on PyPI; FOSDEM 2025 | Design reference only — [PyPI](https://pypi.org/project/flatland-rl) |
| VMAS | GPL-3.0 | PyTorch; Gymnasium, RLlib, TorchRL | 2D physics; transport scenario | tens of thousands of parallel envs | 635 stars | Stage 1.5 continuous physics — [GitHub](https://github.com/proroklab/VectorizedMultiAgentSimulator) |
| JaxRobotarium | not verified | JAX, JaxMARL-compatible | 8 robot coordination scenarios, sim-to-real | 150x faster sim, 20x faster training vs MARBLER | 2025 | Physics-ish fast RL plus real robots — [arXiv](https://arxiv.org/html/2505.06771v3) |
| Open-RMF | not verified (believed Apache-2.0) | ROS 2, C++/Python | multi-fleet task allocation, delivery/patrol, traffic | real-time sim | active forum 2025 | Stage 2 integration — [rmf_task](https://github.com/open-rmf/rmf_task) |
| AWS small warehouse | MIT-0 | ROS 2 / Gazebo world | static world only | n/a | packaged for Jazzy/Rolling; RoboMaker discontinued | Scenery only — [docs.ros.org](https://docs.ros.org/en/jazzy/p/aws_robomaker_small_warehouse_world) |
| Isaac Sim / Isaac Lab, Mega blueprint | NVIDIA / open-source (not verified) | Python, Omniverse | photoreal warehouse, multi-AMR, cuOpt routing | GPU, heavy | active (2026 paper) | Stage 3 high fidelity — [NVIDIA Mega](https://build.nvidia.com/nvidia/mega-multi-robot-fleets-for-industrial-automation/blueprintcard) |
| WareRover | unknown | unknown | order streams, failure injection | unknown | 2026 preprint | Check manually — [arXiv 2602.13999](https://www.arxiv.org/pdf/2602.13999) |

### Inferences
- Recommended starting point for a hobby-to-research project: write a custom lightweight grid environment (Python/NumPy or JAX), modelled on RWARE's layout and request queue and on LoRR's scheduler/planner split. Use MovingAI or LoRR warehouse maps, and use the LoRR Start-Kit for evaluation against published competition baselines. Port to JAX (Jumanji-style) if training throughput becomes the bottleneck.
- Battery and dock modelling would have to be added in every RL-native environment found. That is a possible novelty point for the project.

### Gaps
- No head-to-head throughput comparison across these environments exists in the sources found. The speed ranking above is inferred from each project's own claims, which use different metrics: observations per second, relative speedups, or qualitative statements.
- Last-commit dates for most GitHub repos could not be read from the fetched pages.
