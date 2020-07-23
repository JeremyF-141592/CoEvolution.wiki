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