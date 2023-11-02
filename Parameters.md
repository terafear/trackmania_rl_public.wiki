# AI Parameters for TrackMania RL Agent

This document outlines the various tunable parameters for the reinforcement learning agent designed for the game TrackMania. Adjusting these parameters can optimize the agent's performance and adaptability to different tracks and scenarios.

All the aforementioned parameters and configurations in this wiki page can be found in the `misc.py` file.

## Screen dimensions

Parameters related to game rendering and the resolution that the neural network uses for processing.

- **W_screen**: The width of the screen in pixels. This determines the horizontal resolution of the game view.
- **H_screen**: The height of the screen in pixels. This sets the vertical resolution of the game view.
- **W_downsized**: The width of the downsized image that is fed to the neural network. Downsizing is typically done to reduce the computational load.
- **H_downsized**: The height of the downsized image that is fed to the neural network.

## Game speed and timing

Parameters that control the in-game time progression and its relationship to the agent's actions.

- **running_speed**: Defines the speed at which the agent runs in the game. Affects how quickly the agent can traverse the environment.
- **tm_engine_step_per_action**: Specifies how many game engine steps occur between each action the agent takes. This controls the granularity of control the agent has over its movements.
- **ms_per_tm_engine_step**: Represents the real-world duration of a single game engine step, measured in milliseconds.
- **ms_per_action**: The real-world time duration between agent actions, in milliseconds. It's a product of `tm_engine_step_per_action` and `ms_per_tm_engine_step`.

## Neural network inputs

Details on the specific inputs that the neural network uses to make decisions.

- **n_zone_centers_in_inputs**: Indicates the number of zone centers (specific points or regions of interest in the environment) the neural network considers when making a decision. Including more zones can provide the network with more context but might increase computational complexity.

## Rollout cutoff

Parameters concerning when to terminate a rollout, or a sequence of agent-environment interactions.

- **cutoff_rollout_if_race_not_finished_within_duration_ms**: The maximum time duration allowed for a rollout. If the race isn't completed or no VCP (Virtual Check Point) is passed within this time, the rollout is terminated.
- **cutoff_rollout_if_no_vcp_passed_within_duration_ms**: The max duration a rollout can continue without passing a VCP. Useful to prevent the agent from getting stuck in certain game states.

## Temporal mini-race duration

Controls the temporal segmentation of a race for more fine-grained evaluation or decision-making.

- **temporal_mini_race_duration_ms**: The duration of each segment or mini-race, measured in milliseconds.
- **temporal_mini_race_duration_actions**: How many agent actions constitute a mini-race. Useful to understand agent performance at different race segments.

## Exploration

Parameters that manage the balance between trying new strategies (exploration) and using known successful strategies (exploitation).

- **epsilon**: Used in epsilon-greedy exploration; defines the probability that the agent will take a random action instead of what it deems best.
- **epsilon_boltzmann**: Governs the likelihood of exploration versus exploitation in Boltzmann exploration.
- **tau_epsilon_boltzmann**: Controls the decay of epsilon in Boltzmann exploration. Faster decay makes the agent more exploitative sooner.
- **tau_greedy_boltzmann**: Regulates the decay rate of taking known successful actions in Boltzmann exploration.
- **discard_non_greedy_actions_in_nsteps**: Determines whether to discard non-greedy (exploratory) actions from the replay buffer after a certain number of steps.

## Replay buffer

Parameters governing the agent's memory, where past experiences are stored for learning.

- **buffer_test_ratio**: The portion of the replay buffer reserved for testing, ensuring validation doesn't affect training data.
- **n_steps**: The number of future steps considered when estimating the return of an action, combining both immediate and future rewards up to the nth step to better inform the agent's decisions.

## Rewards

Defines the incentives the agent gets for various actions or states, guiding its behavior.

- **constant_reward_per_ms**: A steady reward given per millisecond, motivating the agent to keep playing.
- **reward_per_m_advanced_along_centerline**: Encourages the agent to stay centered on the road by rewarding forward movement along the center.
- **reward_per_ms_press_forward**: Additional incentive for the agent to keep moving forward.

## Neural network architecture

Insights into the design and dimensions of the neural network.

- **conv_head_output_dim**: The output size of the convolutional head, capturing detail from input images.
- **iqn_embedding_dimension**: In IQN (Implicit Quantile Networks), this is the size of the embeddings for different quantiles.
- **iqn_k**: This parameter represents the number of quantile samples used for the estimation of the Q-values during the forward pass of the network. In the context of IQN, quantiles are used to approximate the full distribution of Q-values. By sampling multiple quantiles, the network can capture a more comprehensive representation of the Q-value distribution. The value of iqn_k determines how many such quantiles are sampled.
- **iqn_kappa**: This parameter is related to the Huber loss used in the training process. The Huber loss is a combination of the mean squared error and the mean absolute error. The iqn_kappa determines the threshold at which the loss transitions from a quadratic to a linear form. In the context of IQN, this loss is used to compute the "pinball loss" between the predicted and target quantile values. The iqn_kappa value affects the sensitivity of this loss to prediction errors.

## Learning

Parameters controlling how the agent updates its knowledge from experiences.

- **AL_alpha**: The learning rate for the Actor-Learner algorithm, determining how much new information overwrites old.
- **memory_size**: Capacity of the replay buffer, affecting how many past experiences the agent can learn from.
- **memory_size_start_learn**: The buffer size at which the agent begins its learning, ensuring a diverse experience set before updates.
- **number_times_single_memory_is_used_before_discard**: How often a memory is reused before discarding, ensuring fresh experiences dominate learning.
- **offset_cumul_number_single_memories_used**: An offset added to the reuse count of a memory before discarding. Useful for biasing certain memories.
- **number_memories_generated_high_exploration_early_training**: Memories generated during early, explorative phases. Crucial for initial strategy formation.
- **high_exploration_ratio**: Ratio of actions taken randomly during early training, fostering initial exploration.

