The code structure was designed around the idea that an unique class is imported between the different parts of the program and coordinates them. This class is the Configuration class of `Parameters.py`.

# The Configuration Class

Many scripts in the repository import the Configuration, and the Configuration itself imports through the function `.make()` all the shared elements needed throughout the execution. The Configuration centralizes the ipcluster interface and variables such as the type of agents, the type of environments, the type of optimizers and the archive.

The Configuration mainly defines an **agentFactory**, an **environmentFactory** and a **metric**.

# Agents and Environments

Agents and Environments are objects that implement their correponding abstract classes from the ABC/ folder. The environment must therefore implement a .__call__() method, taking in an agent as an argument and returning the result of a **metric**. 

The corresponding factories are intended to be classes that can generate new agents or environments according to predefined generation parameters.

# Metric

A metric is a function used to do post-treatment of an environment-agent interaction. If one needs to do a certain transformation of the fitness according the trajectory an agent took in the state space throughout its evaluation, the transformation happens there.

All metrics are meant to be defined in Utiils/Metrics.py
