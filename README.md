# Tabular Q-Learning for MountainCar

An AI coursework project using tabular Q-learning on MountainCar-v0. Continuous position and velocity are discretized into grid cells. The agent learns values for the available actions using an epsilon-greedy policy.

## Experiments

The notebook compares constant, linear, logarithmic and exponential exploration schedules, varies state-grid resolution, and visualizes an estimated state-value surface. It also explores how reward shaping changes the training signal.

The recorded no-exploration evaluation had a mean episode return of **−108.73**, with observed returns from **−200** to **−95**. These are saved results from the coursework run and depend on the configuration and random seed.
