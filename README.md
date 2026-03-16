This project evaluates curiosity-based Reinforcement Learning (RL) in sparse-reward environments, specifically focusing on the Atari game Montezuma’s Revenge. By implementing intrinsic reward mechanisms, the agent is incentivized to explore the environment more effectively than traditional RL approaches.

Key Features

Environment: Utilized OpenAI Gymnasium to simulate the Montezuma’s Revenge Atari environment.

Intrinsic Motivation: Implemented Random Network Distillation (RND) to generate intrinsic rewards based on prediction error, encouraging the agent to visit novel states.

Algorithms: Compared Proximal Policy Optimization (PPO) using clipped-surrogate updates against Deep Q-Networks (DQN).

Frameworks: Built using Python, leveraging libraries for deep reinforcement learning and data analysis.

Results

Survival Increase: The PPO+RND configuration significantly improved exploration, increasing the agent's average survival time from 5 seconds to over 370 seconds.

Exploration: The agent successfully navigated complex, sparse-reward rooms that traditional RL agents often fail to exit
