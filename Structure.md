The code structure was designed around the idea that an unique class is imported between the different parts of the program and coordinates them. This class is the Configuration class of `Parameters.py`.

# The Configuration Class

Many scripts in the repository import the Configuration, and the Configuration itself imports through the function `.make()` all the shared elements needed throughout the execution. The Configuration centralizes the ipcluster interface and variables such as the type of agents, the type of environments, the type of optimizers and the archive.

The Configuration mainly defines an **agentFactory**, an **environmentFactory**, a **metric** and an **optimizer**.

# Agents and Environments

Agents and Environments are objects that implement their correponding abstract classes from the ABC/ folder. The environment must therefore implement a .\_\_call\_\_() method, taking in an agent as an argument and returning the result of a **metric**. 

The corresponding factories are intended to be classes that can generate new agents or environments according to predefined generation parameters.

# Metric

A metric is a function used to do post-treatment of an environment-agent interaction. If one needs to do a certain transformation of the fitness according the trajectory an agent took in the state space throughout its evaluation, the transformation happens there.

All metrics are meant to be defined in Utiils/Metrics.py

# Optimizer

The optimizer is used for gradient based approaches. In POET, the local optimisation is made by doing a stochasting evaluation of a gradient and applying a step forward using the Adam optimizer.

The optimizer is designed to assign the step to a given gradient estimation and a set of parameters, defining the state an agent is currently in regarding to its learning process. (e.g. the amount of previous steps taken, used to reduce the current step size)

# Data saving

At each iterations of an execution, a file named "Stats.json" is generated containing differents measures made on the fly.
Due to the complexity of the different algorithms, the format of this file is not real JSON but a JSON element is saved on each line of the file. This way, different numbers of measurements can be made during different iterations, and the state of one algorithm at a precise iteration is easily found.

However, this approach complexifies the data extraction afterwards. In order to compile informations, multiple functions are defined in the `Utils/Stats.py` file. There are two main functions:
*`bundle_stats`, designed to be called at the end of each iteration of an algorithm. This function builds a dictionary of informations at a given iterations, by manipulating current agents and environments. This dictionary is then saved as an additionnal line in the "Stats.json" file. 

* `unpack_stats`, load a "Stats.json" file and return a dictionary containing all informations, according to the structure {"Information name" : [(Timesteps1, Value1), (Timesteps1, Value2]} where "Value1", "Value2" are the effective informations that were saved and "Timesteps1" and "Timesteps2" are the corresponding time steps at which these informations have been saved.

This precise structure does not need to be used _as is_, the `AnalaysisTools/Plots.py` script generates automatically plots of each informations over time, as well as their mean, std, min and max over each iterations in case of multiple values.


Example : In POET, the information "Paired_fitness" is saved at each iterations, and contains the current fitness of each agent over its paired environment. Therefore, at each iterations, there are multiple values of "Paired_fitness", and the corresponding plots represents the mean, std, min and max of the entire population of agents at each iterations.
