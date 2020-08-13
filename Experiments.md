# Active Experiments Status

### NNSGA Global / Local - CollectBall Medium **2 runs**
> 500k episodes budget - 20 active environments - 30 local iterations / 30 global iterations

### NNSGA Global / Local - CollectBall Medium **2 runs**
> 500k episodes budget - 20 active environments - 30 local iterations / 30 global iterations, generalisation <=> mean of fitness

### NNSGA Global / Local - CollectBall Medium **2 runs**
> 500k episodes budget - 10 active environments - 30 local iterations / 30 global iterations

### NNSGA Global / Local - CollectBall Medium **2 runs**
> 500k episodes budget - 10 active environments - 30 local iterations / 30 global iterations, generalisation <=> mean of fitness

### NNSGA Global / Local - CollectBall Big **1 run**
> 500k episodes budget - 10 active environments - 30 local iterations / 30 global iterations, Predefined HARD environments

### NNSGA Global / Local - CollectBall Medium **1 run**
> 500k episodes budget - 10 active environments - 30 local iterations / 30 global iterations, Predefined HARD environments

### NNSGA Global / Local - CollectBall Medium **1 run**
> 500k episodes budget - 10 active environments - 30 local iterations / 30 global iterations, Predefined PROGRESSIVE environments


***

# To be executed

### NNSGA - PATA-EC vs KNN novelty

### POET - CollectBall with additionnal reward

### NNSGA - PATA-EC vs KNN novelty


***

# Terminated Experiments Status

### NNSGA Global Iterations - CollectBall Small **10 runs**
> 1M episodes budget - 6 active environments - 00 local iterations / 60 global iterations

### NNSGA Local Iterations - CollectBall Small **10 runs**
> 1M episodes budget - 6 active environments - 60 local iterations / 00 global iterations

### NNSGA Global / Local Iterations - CollectBall Small **10 runs**
> 1M episodes budget - 6 active environments - 30 local iterations / 30 global iterations

### All agents vs all environments NSGA-II **10 runs**
> 1M episodes budget - Innefficient

### POET - CollectBall Small **1 runs**
> Sparse reward -> no solution found


***


# Executions Feedback

Over 10 runs, and 1000 random test environments, NNSGA Global iterations only worked better than Local Only and Local/global. Worked also way better than All agents vs All environments NSGA-II. (difference with NNSGA Global only is environment generation, happening at every generation in All agents vs All environments NSGA-II)


***


# Environments & algorithms

|    | Benchmark 2D | Benchmark 80D  | BipedalWalker | CollectBall |
|----|------|-------------|---|---|
| **POET** | clearly avoids non optimal generalist solutions <br> to maximize fitness | **in progress** | 1 small execution, results similar to UberAI |  **in progress** |
| **NNSGA** |  finds multiple non optimal generalist solutions | **in progress** | **in progress** | **in progress**  |
|    |      |             |   |   |
|  _Notes_  | biased by design | probably quite biased as well | costly |   |

# Todo 

Currently established objectives :
* raw fitness **as local objective**
* quantile of fitness over environments **as generalist objective**
* knn over genetotype **as local novelty**
* knn over genetotype **as generalist novelty**
* PATA-EC (changes in agent ranking over environments) **as environment novelty**

Objectives that might be tested : 
* learning progress **as environment objective**
* Adhoc BC **as local novelty**
* knn over reduced dimension BC (PCA / auto-encoder) **as local novelty**
* inverted PATA-EC (changes in environment ranking over agents) **as generalist novelty**

| a  | nice | table       |   |   |
|----|------|-------------|---|---|
| to | put  | experiments |   |   |
|    |      |             |   |   |
|    |      |             |   |   |