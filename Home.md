# TrackMania Reinforcement Learning Project

Welcome to the home wiki page for the TrackMania RL Public repository. This project harnesses the power of reinforcement learning to develop an intelligent agent capable of racing in the TrackMania environment.

## Overview

TrackMania RL is an endeavor to teach machines to race in a simulated racing environment. Leveraging reinforcement learning algorithms, the project aims to train an agent that can not only complete races but also compete with human-like proficiency and strategy.

### Features:

- **Screen Dimensions Handling**: The agent preprocesses the in-game screen, downsizing for optimized neural network processing.
  
- **Custom Game Timing**: Adjust in-game time progression to best suit agent training and action intervals.

- **Neural Network Inputs**: Uses specific in-game zones or regions to guide agent decisions.

- **Rollout Management**: Parameters to manage when a sequence of agent-environment interactions or "rollout" should be terminated.

- **Temporal Mini-Race Analysis**: Segment races for a granular evaluation and decision-making.

- **Exploration vs. Exploitation**: Utilize various algorithms like epsilon-greedy and Boltzmann exploration to balance the agent's strategy discovery and utilization.

- **Replay Buffer**: Store and manage past experiences for the agent's learning process.

- **Reward System**: An extensive reward mechanism to shape the agent's behavior during the race.

- **Learning Management**: Fine-tuned learning parameters to control and optimize the agent's knowledge updates.

## Contribute

We welcome contributions! If you find issues or want to add features, feel free to open an issue or submit a pull request.
