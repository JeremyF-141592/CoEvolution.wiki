# Setting up an experiment

Before actually starting any experiments, multiple parameters need to be carefully selected. Let's suppose we want to run NSGA2 on a CollectBall Medium environment (both the algorithm and the environment are described in the corresponding sections of the wiki).

The first step is the edit the main configuration file, **Parameters.py**. We need to specify that we want to use the CollectBall environment, defined in the file "Objects/Environments/CollectBall.py" with a medium setup and 8 balls.

As such, we need to edit the `.make()` function and specify : 

    from Objects.Environments.CollectBall import CollectBallFactory
    Configuration.envFactory = CollectBallFactory(nb_balls=8,
                                                  setup="SetupMedium.xml")

We also want to use a simple feed-forward neural network as a parameterized controller, with tanh activation functions and two hidden layers of 10 neurons. A fitting controller is defined in the class NeuralAgentNumpy of the file "Objects/Agents/NumpyAgents.py". As it is for the medium setup of CollectBall, the controller needs to have 18 Inputs and 3 outputs.

As such, we need to edit the `.make()` function and specify : 

    from Objects.Agents.NumpyAgent import NeuralAgentNumpyFactory
    Configuration.agentFactory = NeuralAgentNumpyFactory(n_in=18,
                                                         n_out=3,
                                                         n_hidden_layers=2,
                                                         n_neurons_per_hidden=10)

As we want to use NSGA2, we would like to get both the fitness and the state observations of an agent during its evaluation. We subsequently specify the "fitness_bc" metric defined in "Utils/Metrics.py", which does just that. 

    Configuration.metric = fitness_bc

Everything is set up, we can start the experiment.

# Starting an experiment

In order to start our algorithm, we need to start an ipyparallel cluster. The cluster's controller must run in the root directory of the repository, otherwise python imports may fail. Unless we want to use PBS, we can start a 32 processes cluster easily with the command :

    ipcluster start -n 32

If the experiment is intended to run with PBS, please refer to the next section.

Once the cluster is fully ready, we can start the experiment and specify our desired parameters. Let's say we would like to have a NSGA2 agent population size of 100 individuals, save each time the last iteration only to the "MyExperiment" directory, and stop the experiment at either 1000 iterations or 20000 evaluations.

    python Main_nsga2.py --pop_size 100 --save_mode last --save_to MyExperiment --T 1000 --max_budget 20000

And voilà ! The experiment is currently running, and many files have been generated in the "MyExperiment" directory, indicating all of the parameters used.
 
### Using Ipyparallel with PBS

The configuration that was used to work with PBS needs the following additions in the ./ipython/profile_default/ipcontroller_config.py file : ` c.HubFactory.ip = "*"`

In order to submit a job with N process, proceed to start ipcontroller in the working directory, wait for the controller to be ready, start ipengine with mpiexec, wait for the engines to be ready and only then the algorithm can be started.

Using a python virtualenv on which ipyparallel is installed, and adding the --q and -q option to minimize the logs, the code is as follows :


    source /home/$USER/venv/bin/activate
    ipcontroller --q &
    sleep 20
    mpiexec -n 96 -q ipengine &
    sleep 50
    python Main_poet.py 


Be sure to load the appropriate modules if needed.

# Analysing an experiment

During an experiment, we track some values that we may find interesting, and save them to the "Stats.json" file. More information on this can be found in the "Getting into the code/Structure" page of the wiki.

Theses values can be extracted afterwards with tools found in the "AnalysisTools" folder. There are two main scripts useful in most of the cases, `Plots.py` and `AlgorithmComparison.py` used to respectively generate plots from saved data and compare agents from different executions on a test set of newly generated environments.

For `Plots.py`, simply specify the path to an execution folder at the top of the file and a new subfolder will be generated containing relevant plots.

For `AlgorithmComparison.py`, start the cluster again and select the number of new environments to be generated at the top of the file.
Move the different execution folder into a parent folder, run the script and specify the path to the parent directory containing all executions. Results will be saved as a dictionary in a binary file, located in the parent directory.

The `ResultsExtraction.py` script can then be used to arange and plot theses results.


