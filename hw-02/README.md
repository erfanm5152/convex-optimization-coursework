# Gradient methods and trust regions

## Problem

Compare iterative methods on quadratic systems and a nonlinear objective.

## Approach

The notebook uses a custom PyTorch gradient descent update, constructs tridiagonal and Hilbert systems for conjugate gradient, then applies a Dogleg step and updates the trust radius on the Rosenbrock function.

```mermaid
flowchart LR
    A["Initialize parameters"]
    B["Build the local model"]
    C["Update the iterate or trust radius"]
    D["Track convergence"]
    A --> B --> C --> D
```

## Results and examples

The plots show progress across iterations. The condition of the matrix and the quality of the local quadratic model affect convergence.

![Recorded trace from the trust-region work](result-11.png)

Recorded trace from the trust-region work · archived submission, page 11.

![Objective surface from the gradient method comparison](result-4.png)

Objective surface from the gradient method comparison · archived submission, page 4.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

NumPy, PyTorch, matplotlib. Matrices and objectives are generated in the notebook.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
- [report.pdf](report.pdf)
