# NSGA-II
    Deb, K., Pratap, A., Agarwal, S., & Meyarivan, T. A. M. T. (2002). A fast and elitist multiobjective genetic algorithm: NSGA-II.

NSGA-II is an elitist evolutionary algorithm, in which the selection of individuals at each generation is made according the pareto-dominance relation on a set of objectives.

# POET

    Wang, R., Lehman, J., Clune, J., & Stanley, K. O. (2019). Paired open-ended trailblazer (poet): Endlessly generating increasingly complex and diverse learning environments and their solutions.

    Wang, R., Lehman, J., Rawal, A., Zhi, J., Li, Y., Clune, J., & Stanley, K. O. (2020). Enhanced POET: Open-Ended Reinforcement Learning through Unbounded Invention of Learning Challenges and their Solutions.

POET is a Co-Evolutionary algorithm that aims at continuously creating new challenges and their solutions. POET creates pairs of agents and environments, and evolves them following 3 successive distinct phases : 
* The local optimisation, where each agent get optimized on its paired environment. This phase is effected by _Evolution Strategies_ (Salimand et al. 2017), in which a gradient is estimated and fed to an optimizer, in the case of the original POET and by default in the repository, the Adam optimizer is used.
* The transfer, in which each agent is evaluated on each other environment, and if one incoming agent has a better fitness than the one paired with a given environment, it may take its place.
* The environment mutation, in which environments are mutated and selected according fitness criteria and to the PATA-EC criterion described in POET Enhanced.

# NNSGA

We propose a new algorithm 