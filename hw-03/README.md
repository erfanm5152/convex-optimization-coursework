# Dual formulations and decision boundaries

## Problem

Formulate cable routing and classification problems and use primal and dual solutions to reason about a two-player game.

## Approach

Three examples optimize a route from tabulated constraints, solve the row and column players' linear programs, and compute a two-class boundary with a margin.

```mermaid
flowchart LR
    A["Load input constraints"]
    B["Formulate the optimization problem"]
    C["Solve both sides where applicable"]
    D["Inspect the geometry"]
    A --> B --> C --> D
```

### Experimental design

For the game, the primal and dual formulations optimize expected payoffs from opposite sides of the same payoff matrix. In the classifier, the fitted boundary trades margin separation against slack. The cable example makes a different trade-off between route geometry and constraints from the building measurements.

## Results and examples

Compare the two optimal game values, and check the separation and margin geometry in the plots.

![Optimized cable profiles under the assignment constraints](result-3.png)

Optimized cable profiles under the assignment constraints · archived submission, page 3.

![Two classes and the fitted decision boundary with margins](result-8.png)

Two classes and the fitted decision boundary with margins · archived submission, page 8.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

CVXPY, NumPy, pandas, matplotlib. HW3.zip in the course materials supplies Buildings_1/2.xlsx and class0/1.csv.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
- [report.pdf](report.pdf)
