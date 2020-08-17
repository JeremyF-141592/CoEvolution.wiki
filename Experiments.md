# Active Experiments Status

### NNSGA - PATA-EC VS KNN novelty
`CollectBall, 1M evaluations, 5 independant runs of each`

### NNSGA - Fixed environments Hard VS Hard+Easy VS Easy VS Selected environments
`CollectBall, 1M evaluations, 5 independant runs of each`

### NNSGA - Generalisation objective - Minimum VS Mean
`CollectBall, 1M evaluations, 5 independant runs of each`

### POET with additionnal reward
`CollectBall, 1M evaluations, 5 independant runs`


***

# To be executed


### Evolution Strategies (Sallimans 2017)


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


# Test Feedback

Over 10 runs, and 1000 random test environments, NNSGA Global iterations only worked better than Local Only and Local/global. Worked also way better than All agents vs All environments NSGA-II. (difference with NNSGA Global only is environment generation, happening at every generation in All agents vs All environments NSGA-II)


***

| a  | nice | table       |   |   |
|----|------|-------------|---|---|
| to | put  | experiments |   |   |
|    |      |             |   |   |
|    |      |             |   |   |