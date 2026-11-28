# CSAI4014 – Algorithms for Intelligent Systems and Robotics
## Laboratory Experiments 1–8

This repository/report collection documents eight laboratory experiments covering signal analysis, classical search, optimization, reinforcement learning, neural networks, mobile-robot navigation, and manipulation-skill transfer.

## Experiments

### Experiment 1 – Time and Frequency Domain, and the Pendulum
Analyses a sampled composite signal in the time and frequency domains. The experiment demonstrates FFT peak recovery, aliasing and spectral leakage, and numerically simulates nonlinear pendulum motion under different damping conditions and initial amplitudes.

### Experiment 2 – The Eight Queens Problem
Formulates N-Queens as a constraint-satisfaction problem. Generate-and-test and recursive backtracking are compared for board sizes \(n = 4\) to \(10\), using row and diagonal conflict checks.

### Experiment 3 – Breadth-First and Depth-First Search
Models a maze as a graph and implements BFS and DFS using a shared frontier-based search routine. The experiment compares path length, expanded cells and frontier behaviour. For equal step costs, BFS returns a shortest path; DFS may explore fewer states but can return a longer route.

### Experiment 4 – Hill Climbing
Studies steepest-ascent hill climbing on a multimodal one-dimensional objective and the eight-queens problem. Random restarts are used to examine local-optimum traps and the probability of finding a global solution.

### Experiment 5 – Reinforcement Learning (Tabular Q-Learning)
Trains a policy in a grid-world environment using tabular Q-learning and ε-greedy exploration. The experiment compares exploration rates and evaluates the learned policy using greedy actions.

### Experiment 6 – A Simple Neural Network
Implements a feed-forward neural network and backpropagation in NumPy to learn the XOR mapping. Different learning rates and hidden-unit initialization are examined, including the effect of symmetric zero-weight initialization.

### Experiment 7 – Reactive Navigation and Obstacle Avoidance in Webots
Simulates sensor-based obstacle avoidance in Webots:
- **e-puck swarm:** Braitenberg-style reactive control using infrared proximity sensors.
- **Pioneer 3-DX:** lidar-based follow-the-gap navigation.

The experiment studies how speed, clearance and controller parameters affect collision avoidance and exploration. Reactive obstacle avoidance can be safe while still producing inefficient exploration if the controller has no memory or goal.

### Experiment 8 – Cross-Embodiment Transfer of a Manipulation Skill
Investigates transfer of a pick-and-place skill across robot arms with different kinematics and dimensions. The supplied PyBullet project uses KUKA iiwa, Franka Panda, xArm6 and a 70%-scale KUKA mini. Joint-space replay, task-space control, behaviour cloning and multi-embodiment training are compared.

The experiment highlights the value of shared task-space observations/actions with robot-specific inverse-kinematics adapters. Physical reachability remains a limitation even when a shared interface is used.

## Software and Tools

The experiments use the software and environments described in the lab report, including:

- Python and scientific-computing libraries such as NumPy and SciPy
- Matplotlib for plots and visualizations
- Webots for mobile-robot simulation (Experiment 7)
- PyBullet for robot-arm and manipulation simulation (Experiment 8)

Use the supplied notebooks, scripts, datasets, Webots worlds and PyBullet project files associated with each experiment. Exact package versions and run commands should be taken from the respective project files or lab instructions.

## Suggested Repository Structure

```text
.
├── README.md
├── Experiment-1/
│   └── notebook-or-script
├── Experiment-2/
│   └── notebook-or-script
├── Experiment-3/
│   └── notebook-or-script
├── Experiment-4/
│   └── notebook-or-script
├── Experiment-5/
│   └── notebook-or-script
├── Experiment-6/
│   └── notebook-or-script
├── Experiment-7/
│   ├── swarm_arena.wbt
│   └── pioneer_lidar.wbt
└── Experiment-8/
    └── PyBullet-project-files
```

This is a suggested organization; actual filenames and folders may differ from the submitted files.

## Running the Experiments

1. Open the notebook or script for the experiment you want to run.
2. Install the dependencies specified by that experiment's source files or lab instructions.
3. Run the code cells or script in order.
4. For Experiment 7, open the supplied Webots world and run the corresponding robot controller.
5. For Experiment 8, launch the supplied PyBullet project and follow its experiment-specific run instructions.
6. Compare the generated outputs with the observations and results documented in the laboratory report.

## Learning Outcomes

Across the eight experiments, the work demonstrates:

- Signal sampling, FFT analysis, aliasing and numerical simulation
- Constraint satisfaction and backtracking
- Graph search with BFS and DFS
- Local search and random-restart optimization
- Reinforcement learning with tabular Q-learning
- Neural-network training and backpropagation
- Reactive mobile-robot navigation
- Cross-embodiment manipulation transfer

## Notes

- This README summarizes the experiments included in the laboratory report; it does not replace the individual experiment notebooks, code, or full report.
- Results and observations should be checked against the submitted experiment files.
- Acknowledge external sources and AI assistance in accordance with course requirements.
