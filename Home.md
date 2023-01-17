Welcome to the Forecasting_MTCO_Prices_with_SVR_through_Simulated_Annealing wiki!

## So..why SVR?
SVR-based models __do not suffer from over-fitting problems__. ie; _high accuracy for training dataset and low for test dataset;_ as they are based on structural risk minimization (SRM) principle `(tuning the capacity of the classifier to the available amount of training data)` which always guarantee a unique, global and optimal solution.

### Why Optimization is Used in SVR?
SVM can gives good prediction even with fewer amount of data, the only disadvantage of using SVR technique is that it `requires an efficient parameter optimization to give prediction with higher accuracy.`

SVR model parameters nee to be optimized via some optimization technique such as:
1. Grid search methodology with 10-fold cross-validation
2. Particle swarm optimization (PSO)
3. Ggenetic algorithm (GA)
4. Differential evolution (DE)
5. Simulated Annealing (SA) & etc

The more robust the optimization the SVR model parameters, the better is the prediction accuracy and generalization of the SVR model. 

## Annealing
It comes from the technique of `Annealing` in metallurgy. 
  + It's a technique where metal is heated to high temperature and slowly cooled down to improve its pysical properties. 
  + When the metal is hot, the molecules randomly rearrange themselves at a rapid pace. If it being cooled down abruptly, there will be more bubbles and the molecules moves are instabilized. 
  + This is why the metal is being cooled slowly as the rearrangment of the molecules occurs in accordance to the speed of the cooling process until it becomes stabilized, hence the resultant metal will be desired workable metal. 
  + The factors of time and metal's energy at a particular time will supervise the entire process. 
  
### Simulated Annealing Algorithms
In ML, Simulated Annealing Algorithm mimics the Annealing process and is used to find optimal (or most predictive) features in the feature selection process. 

Heuristic and metaheuristic optimization techniques have played a significant role in managing and providing better performance solutions. 
  + `Heuristic` : is a technique aimed to solve a problem faster when traditional techniques are too slow
  + `Metaheuristic` : is a higher-level techninque or heuristic that seeks, generates, or selects a heuristic that may provide a sufficiently good solution to an optimization problem. 
    + it's also a way to find solutions to optimization problem. In constrast to other optimization procedures, they are often motivated more by analogy to some process in nature (in this case 'Annealing') and don't guarantee finding globally optimal solutions. 
    + On the other hand, they work in much broader contexts compared to other optimization algorithms like linear programming. 
    + The constrains on the cost function are much more lenient (a convex cost function is not needed for stuff like simulated annealing to work).
    + As such, metaheuristic can be and are (mostly stochastic gradient descent of Neural Network [NN]) used to train machine learning models. But, metaheuristics are also used for other optimization problems outside of ML.From `energy-minimization-based-simulations in physics` to `combinatorial-optimization-problems in operations research`.
 
 When to consider Simulated Annealing?
 It is an ideal candidate if several parameters of the same type needs to be optimized at once (vectors). I personally use this algorithm when __I want to reach at least a satisfactory solution extremely quickly.__ If I want the solution to be as accurate as possible, I turn to genetic algorithm.
  
