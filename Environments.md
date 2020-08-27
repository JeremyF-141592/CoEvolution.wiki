Any environment should be able to _evolve_, it is the only requierement in order to be implemented. The corresponding abstract class intends an environments to be used as a function taking in an agent and returning a fitness + observation.

# BipedalWalkerCPPN


Re-implementation of the environment used in POET Enhanced (Wang, R. et al. 2020).
The environment is based on open-ai gym BipedalWalker, but here the landscape is drawn by a Convolutionnal Pattern Producing Network (CPPN) evolved with NeuroEvolution of Augmenting Topologies (NEAT).

**Requirements**

Gym (https://github.com/openai/gym)

neat-python (https://github.com/CodeReclaimers/neat-python)

# CollectBall

2 Wheeled robot inside a maze, collecting balls and dropping them into a goal.
Robot is by default equiped with 10 sensors : 3 proximity lasers sensing walls, 2 bumpers (left/right), 2 light sensors sensing balls represented as sources of light, 2 light sensors sensing goal represented as a source of light and one sensor indicating if a ball is held.
The environment is parameterized by a XML file, which can be edited in order to change the sensors of the robot.

The controller controls both wheels and a "grabbing value" indicating if the robot has to grab or release a ball. (<0 release, >0 hold)
Environment mutation corresponds to a translation of the balls + translation and rotation of the initial position of the robot at the start of one episode. The goal is positionned at the initial position of the robot.

**Requirements**

pyFastSim (https://github.com/alexendy/pyfastsim)

## Robot configurations
### Small - 7 sensors + bumpers
  <light_sensor angle="-20" color="0" angular_range="50"/>
  <light_sensor angle="20" color="0" angular_range="50"/>

  <light_sensor angle="-20" color="1" angular_range="50"/>
  <light_sensor angle="20" color="1" angular_range="50"/>

  \<laser range="100" angle="45"/>
  \<laser range="100" angle="0"/>
  \<laser range="100" angle="-45"/>

### Medium - 15 sensors + bumpers 
  <light_sensor angle="0" color="0" angular_range="10"/>
  <light_sensor angle="-25" color="0" angular_range="40"/>
  <light_sensor angle="-65" color="0" angular_range="40"/>
  <light_sensor angle="25" color="0" angular_range="40"/>
  <light_sensor angle="65" color="0" angular_range="40"/>

  <light_sensor angle="0" color="1" angular_range="10"/>
  <light_sensor angle="-25" color="1" angular_range="40"/>
  <light_sensor angle="-65" color="1" angular_range="40"/>
  <light_sensor angle="25" color="1" angular_range="40"/>
  <light_sensor angle="65" color="1" angular_range="40"/>
  
  \<laser range="100" angle="60"/>
  \<laser range="100" angle="30"/>
  \<laser range="100" angle="0"/>
  \<laser range="100" angle="-30"/>
  \<laser range="100" angle="-60"/>

### Big - 21 sensors + bumpers 
  <light_sensor angle="0" color="0" angular_range="30"/>
  <light_sensor angle="-30" color="0" angular_range="30"/>
  <light_sensor angle="-60" color="0" angular_range="30"/>
  <light_sensor angle="-90" color="0" angular_range="30"/>
  <light_sensor angle="30" color="0" angular_range="30"/>
  <light_sensor angle="60" color="0" angular_range="30"/>
  <light_sensor angle="90" color="0" angular_range="30"/>

  <light_sensor angle="0" color="1" angular_range="30"/>
  <light_sensor angle="-30" color="1" angular_range="30"/>
  <light_sensor angle="-60" color="1" angular_range="30"/>
  <light_sensor angle="-90" color="1" angular_range="30"/>
  <light_sensor angle="30" color="1" angular_range="30"/>
  <light_sensor angle="60" color="1" angular_range="30"/>
  <light_sensor angle="90" color="1" angular_range="30"/>
  
  \<laser range="200" angle="60"/>
  \<laser range="200" angle="40"/>
  \<laser range="200" angle="20"/>
  \<laser range="200" angle="0"/>
  \<laser range="200" angle="-20"/>
  \<laser range="200" angle="-40"/>
  \<laser range="200" angle="-60"/>

# Custom CartPole

Open-ai gym CartPole, the mutation corresponds to uniform random variation of pole length, pole mass and cart mass.

**Requirements**

Gym (https://github.com/openai/gym)


# 2D Benchmark

In this benchmark, the agent is considered to be a real number, and the environment is considered to be also a real number. Both of these values maps onto a fitness, such that if x is the agent and y the environment, their fitness is f(x,y). This benchmark makes a clear and visual representation of an expected behaviour, it has however the downside of being quite far from a real physical simulation. Some mecanisms that work in more complex simulation might not work here and vice-versa. PATA-EC is an exemple of ineffective mecanism in this benchmark. 

The function f, whichs maps the fitness of each environments, is defined directly in the environment file `Benchmark2D.py`.

The results of one execution can then be visualized on a 2D plot, via the `AnalysisTools/Benchmark2DAnimation.py` script.

# Distance Benchmark

In this benchmark, an agent is considered a point in a N-dimensional real space. The environment is parameterized to have a set of "specialist" reference points, and a set of "generalist" reference points in the same space. Each of the reference point have a predefined associated fitness, and the fitness of an agent is given by the mean of fitness of each reference point pondered by the inverse squared distance between the agent and the reference points. It follows that the agent maximizing fitness for any environment is the one directly placed on the reference point with the maximum fitness.
In a mutation, the specialist points are moved uniformly in space as the generalist points stays still. 
By doing this, the fitness of an agent placed on a generalist reference point is invariant to environment mutation.

This benchmark allows one to evaluate a tendency of an algorithm to follow fitness maxima as the environment mutates instead of finding invariant solutions. It is however difficult to maximize fitness in such an environment, because the fitness is by design locally convex around every reference point.