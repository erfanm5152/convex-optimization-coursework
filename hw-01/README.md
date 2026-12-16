# Model convex programs

## Problem

Express constraints and objectives in a form a convex solver can verify, including a fixed-demand network flow.

## Approach

The notebooks model a constrained two-variable objective, enforce conservation at each network node, and rewrite expressions into disciplined convex programming forms using CVXPY atoms and auxiliary variables.

```mermaid
flowchart LR
    A["Construct variables"]
    B["Encode constraints and domains"]
    C["Solve with CVXPY"]
    D["Inspect values and status"]
    A --> B --> C --> D
```

### Experimental design

The network example represents the source and sink as fixed supplies and demands. At intermediate vertices, the net flow balances locally. The optimization objective then chooses a feasible route by minimizing the weighted total flow. For the DCP questions, check that the reformulated expression retains the original domain before comparing solver outputs.

## Results and examples

Read the solver status and objective together. A reformulated constraint must preserve the original feasible set, including domain bounds.

![Solver outputs for the disciplined convex programming reformulations](result-7.png)

Solver outputs for the disciplined convex programming reformulations · archived submission, page 7.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

CVXPY, NumPy, matplotlib. The practical examples are self-contained.

## Submitted artifacts

- [question-10.ipynb](question-10.ipynb)
- [question-11.ipynb](question-11.ipynb)
- [question-9.ipynb](question-9.ipynb)
- [report.pdf](report.pdf)
