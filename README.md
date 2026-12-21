# Awesome Warehouse Simulation

A curated list of open source simulators, reinforcement-learning environments, path-finding solvers, optimisation tools, benchmarks and papers for studying warehouses, fulfilment robots and intralogistics.

Modern fulfilment centres move goods with fleets of mobile robots, conveyors and people, and most of the decisions that matter (which robot takes which order, which path it drives, where stock is stored, when to replenish) are hard to test on a live floor. A **warehouse simulator** lets you replay a shift from a seed and compare policies on the same orders. **Reinforcement-learning environments** wrap such simulators so that learned policies can be trained and benchmarked against hand-written rules. **Multi-agent path finding (MAPF)** solvers plan collision-free routes for hundreds of robots at once, and classic **operations research** solvers handle routing, packing and scheduling. This list collects open projects in each of these areas, plus general discrete-event simulation libraries, fleet control systems, public benchmarks and the papers behind them.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" are disclosed in [Disclosure](#disclosure).

## Contents

- [Warehouse and fulfilment simulators](#warehouse-and-fulfilment-simulators)
- [Reinforcement-learning environments](#reinforcement-learning-environments)
- [Multi-agent path finding](#multi-agent-path-finding)
- [Discrete-event simulation libraries](#discrete-event-simulation-libraries)
- [Fleet control systems](#fleet-control-systems)
- [Optimisation solvers](#optimisation-solvers)
- [Benchmarks and datasets](#benchmarks-and-datasets)
- [Papers](#papers)
- [Related lists](#related-lists)

## Warehouse and fulfilment simulators

- [Isaac Sim](https://github.com/isaac-sim/IsaacSim) - Robotics simulator built on NVIDIA Omniverse, with physics, sensor simulation and warehouse scenes for testing mobile robots and manipulators.
- [RAWSim-O](https://github.com/merschformann/RAWSim-O) - Agent-based discrete-event simulation framework for Robotic Mobile Fulfillment Systems, with pluggable order, storage and robot-control strategies.
- [WareMax](https://github.com/darg-labs/waremax) - Deterministic Rust simulator of a robotic mobile fulfilment warehouse, with Gymnasium environments, heuristic dispatching baselines and an LLM-agent tool interface (maintained by the list authors).

## Reinforcement-learning environments

- [Jumanji](https://github.com/instadeepai/jumanji) - Suite of reinforcement-learning environments written in JAX, including a robot warehouse, bin packing and vehicle routing.
- [MABIM](https://github.com/VictorYXL/ReplenishmentEnv) - Multi-agent benchmark for inventory management: a configurable replenishment environment for operations-research and reinforcement-learning methods.
- [opsgym](https://github.com/skelf-labs/opsgym) - Procedural scheduling, routing, packing, rostering and batching tasks with exact verifiers scored against a solver-certified optimum, exposed as Gymnasium environments (maintained by the list authors).
- [OR-Gym](https://github.com/hubbs5/or-gym) - Gym environments for operations-research problems such as knapsack, bin packing, vehicle routing, inventory management and supply-chain networks.
- [POGEMA](https://github.com/Cognitive-AI-Systems/pogema) - Partially observable grid environment for many agents, used to train and benchmark learned multi-agent path-finding policies, including lifelong warehouse-style tasks.
- [RL4CO](https://github.com/ai4co/rl4co) - PyTorch library of environments, policies and baselines for reinforcement learning on combinatorial optimisation, including vehicle routing and scheduling.
- [RWARE](https://github.com/semitable/robotic-warehouse) - Multi-robot warehouse environment for cooperative multi-agent reinforcement learning, in which robots fetch and deliver requested shelves.

## Multi-agent path finding

- [LaCAM3](https://github.com/Kei18/lacam3) - Search-based solver that finds paths for thousands of agents quickly and then refines them towards optimal solutions.
- [libMultiRobotPlanning](https://github.com/whoenig/libMultiRobotPlanning) - C++ library of task and path planning algorithms for multi-robot systems, including CBS, ECBS and assignment variants.
- [MAPF-GPT](https://github.com/CognitiveAISystems/MAPF-GPT) - Transformer model trained by imitation on expert trajectories that picks each agent's next move in multi-agent path finding.
- [MAPF-LNS2](https://github.com/Jiaoyang-Li/MAPF-LNS2) - Solver that repairs collisions in multi-agent path-finding solutions with large neighbourhood search (research and non-profit licence).
- [PRIMAL](https://github.com/gsartoretti/PRIMAL) - Distributed reinforcement- and imitation-learning code for decentralised multi-agent path finding.
- [RHCR](https://github.com/Jiaoyang-Li/RHCR) - Rolling-horizon solver for lifelong multi-agent path finding in large automated warehouses (research and non-profit licence).

## Discrete-event simulation libraries

- [JaamSim](https://github.com/jaamsim/jaamsim) - Java discrete-event simulation environment with a drag-and-drop interface and 3D graphics, often used for logistics and material-handling models.
- [salabim](https://github.com/salabim/salabim) - Python discrete-event simulation package with processes, queues, resources, statistics and 2D/3D animation.
- [SimPy](https://gitlab.com/team-simpy/simpy) - Process-based discrete-event simulation framework for Python, built on generators.

## Fleet control systems

- [Open-RMF](https://github.com/open-rmf/rmf) - Framework for coordinating mixed robot fleets that share space, doors and lifts, with traffic management, task allocation and simulation demos.
- [openTCS](https://github.com/openTCS/opentcs) - Transportation control system for fleets of automated guided vehicles and mobile robots, with a loopback driver for simulated vehicles and VDA 5050 support.

## Optimisation solvers

- [jsprit](https://github.com/graphhopper/jsprit) - Java toolkit for rich vehicle routing problems, built on ruin-and-recreate metaheuristics.
- [OR-Tools](https://github.com/google/or-tools) - Google's operations-research suite, with the CP-SAT solver, linear-programming wrappers and dedicated vehicle-routing and scheduling libraries.
- [PyVRP](https://github.com/PyVRP/PyVRP) - Python package for vehicle routing problems with a fast hybrid genetic search solver.
- [Timefold Solver](https://github.com/TimefoldAI/timefold-solver) - Constraint solver for Java and Kotlin used for vehicle routing, employee rostering and task scheduling.
- [VROOM](https://github.com/VROOM-Project/vroom) - Vehicle routing engine that solves pickup-and-delivery, time-window and capacity-constrained routing problems in milliseconds to seconds.

## Benchmarks and datasets

- [Amazon Last Mile Routing Research Challenge](https://registry.opendata.aws/amazon-last-mile-challenges/) - Open dataset of real delivery routes, stops and packages released for research on learned route sequencing.
- [League of Robot Runners Start-Kit](https://github.com/MAPF-Competition/Start-Kit) - Starter code, simulator and problem instances for the League of Robot Runners competition on lifelong multi-robot task assignment and path planning.
- [MovingAI MAPF benchmarks](https://movingai.com/benchmarks/mapf.html) - Standard grid maps and scenario files for multi-agent path finding, including warehouse layouts.

## Papers

- [Benchmarking Multi-Agent Deep Reinforcement Learning Algorithms in Cooperative Tasks](https://arxiv.org/abs/2006.07869) - Paper that introduced the multi-robot warehouse (RWARE) task and compared multi-agent RL algorithms on it.
- [Coordinating Hundreds of Cooperative, Autonomous Vehicles in Warehouses](https://ojs.aaai.org/aimagazine/index.php/aimagazine/article/view/2082) - Article describing the Kiva system that introduced goods-to-person robotic fulfilment.
- [Lifelong Multi-Agent Path Finding in Large-Scale Warehouses](https://arxiv.org/abs/2005.07371) - Paper on rolling-horizon collision resolution for robots that receive new goals continuously.
- [Multi-Agent Pathfinding: Definitions, Variants, and Benchmarks](https://arxiv.org/abs/1906.08291) - Paper that standardises the terminology, variants and benchmark sets used in multi-agent path finding.
- [RAWSim-O: A Simulation Framework for Robotic Mobile Fulfillment Systems](https://arxiv.org/abs/1710.04726) - Paper describing the RAWSim-O simulator and its decision problems for robotic fulfilment.
- [Scaling Lifelong Multi-Agent Path Finding to More Realistic Settings](https://arxiv.org/abs/2404.16162) - Paper on research challenges for lifelong multi-robot planning, drawn from the League of Robot Runners competition.

## Related lists

- [Awesome Discrete Event Simulation](https://github.com/galenseilis/awesome-des) - Software, books and papers on discrete-event simulation in general.
- [Awesome ML4CO](https://github.com/Thinklab-SJTU/awesome-ml4co) - Papers on machine learning for combinatorial optimisation.
- [Awesome Operations Research](https://github.com/SirMore/Awesome-Operations-Research) - Operations-research frameworks, solvers, libraries and courses.
- [Awesome Supply Chain](https://github.com/kishorkukreja/awesome-supply-chain) - Supply-chain implementations, papers and agents.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by Darg Labs, which also maintains this list, or by its sibling lab Skelf Labs. They are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
