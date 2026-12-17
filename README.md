# rl-leak-detection-wds-prototype
Ongoing prototype: Reinforcement Learning for real-time leak detection in Water Distribution Systems (I-ReTIS Leaks alignment).
# RL-Based Leak Detection in Water Distribution Systems (WDS)
**Status:** Ongoing preliminary prototype (in development)

## Objective
Develop a Python-based Reinforcement Learning (RL) prototype to detect and localize leaks in Water Distribution Systems using synthetic multivariate pressure/flow sensor data under variable demand and sensor noise.

## Alignment with I-ReTIS Leaks
This work directly supports the project's goal of using reinforcement learning models to characterize WDS behavior and enable real-time leakage detection and intelligent operation.

## Current Progress
- [x] Literature review on RL for WDS leak detection
- [x] Synthetic sensor data generator (pressure/flow)
- [ ] RL environment setup (Gym-compatible)
- [ ] DQN/PPO agent implementation
- [ ] Evaluation on held-out scenarios

## Files
- `synthetic_wds_data.py` — generates sample pressure/flow data
- `rl_env_skeleton.py` — skeleton for the RL environment (state/action/reward)

## Author
Raqila Qurban — MSc Data Science, NUST MISIS
