# The Epsilon-Greedy Algorithm 🎯

In this project, I implement the multi-armed bandit algorithm by simulating user
interactions with advertisements that have predetermined probabilities of success.
An agent learns from these interactions by observing successes and failures and
updating its estimates accordingly.

The agent learns by sequentially selecting advertisements and observing binary
rewards (success if the user clicks, failure otherwise). Based on each observation,
the estimated probability of success is updated.

The aim is to examine the trade-off between exploration and exploitation using
different values of epsilon, and to study the convergence behavior of the algorithm
as its performance approaches the optimal probability of success.


## Results

The figure below shows the cumulative average reward over time for different values
of the exploration parameter ε.

![Cumulative Average Reward for different epsilon values](Effect_of_Exploration_Rate.png)

