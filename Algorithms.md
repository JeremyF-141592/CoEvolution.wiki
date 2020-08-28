# NSGA-II
    Deb, K., Pratap, A., Agarwal, S., & Meyarivan, T. A. M. T. (2002). A fast and elitist multiobjective genetic algorithm: NSGA-II.

NSGA-II is an elitist evolutionary algorithm, in which the selection of individuals at each generation is made according the pareto-dominance relation on a set of objectives.

# Evolution Strategies
    Salimans, T., Ho, J., Chen, X., Sidor, S., & Sutskever, I. (2017). Evolution strategies as a scalable alternative to reinforcement learning. 

ES is an algorithm that perform local fitness optimisation in a stochastic gradient evaluation fashion, by randomly sampling the policy's parameters around the current best policy. 

# POET

    Wang, R., Lehman, J., Clune, J., & Stanley, K. O. (2019). Paired open-ended trailblazer (poet): Endlessly generating increasingly complex and diverse learning environments and their solutions.

    Wang, R., Lehman, J., Rawal, A., Zhi, J., Li, Y., Clune, J., & Stanley, K. O. (2020). Enhanced POET: Open-Ended Reinforcement Learning through Unbounded Invention of Learning Challenges and their Solutions.

POET is a Co-Evolutionary algorithm that aims at continuously creating new challenges and their solutions. POET creates pairs of agents and environments, and evolves them following 3 successive distinct phases : 
* The local optimisation, where each agent get optimized on its paired environment. This phase is effected by _Evolution Strategies_ (Salimand et al. 2017), in which a gradient is estimated and fed to an optimizer, in the case of the original POET and by default in the repository, the Adam optimizer is used.
* The transfer, in which each agent is evaluated on each other environment, and if one incoming agent has a better fitness than the one paired with a given environment, it may take its place.
* The environment mutation, in which environments are mutated and selected according fitness criteria and to the PATA-EC criterion described in the POET Enhanced article.

# NNSGA

We propose some variations of a new algorithm, currently named Nested-Novelty Search Genetic Algorithm. This name is not quite relevant nor it is elegant but it is practical, at least for now.
The main idea is to keep an active population of agents training simultaneously on a population of different environments, and to co-evolve the environments as the agent population evolves.

The algorithm is split into 3 parts : 
* Local optimisation, in which we pair agent populations with different environment and trains them locally for a given amount of generations.
* Global optimisation, in which we train a generalist population to perform well on the full environment population. The best local agents are transferred into this population at the start of this phase. The best generalists are then transferred into the local populations at the end of this phase.
* Environment mutation, in which environments are mutated and selected.

For each part, we use the NSGA-II algorithm on a set of objectives. As of the 28th of August 2020, experiments have shown that local optimisation does not significantly increase the performance of the algorithm.

![NNSGA pseudo code](https://i.imgur.com/gTh7k2s.png)