# Sparse regression and interior-point optimization

## Problem

Fit sparse models and solve constrained quadratic problems with a barrier method.

## Approach

ADMM2 and ADMM3 split the Lasso objective into local updates and consensus or thresholding steps, with LassoCV as a reference. A separate simulation uses Newton centering inside a logarithmic barrier loop.

```mermaid
flowchart LR
    A["Split the objective or define the barrier"]
    B["Update local variables or take a Newton step"]
    C["Measure residuals or the gap"]
    D["Compare configurations"]
    A --> B --> C --> D
```

### Experimental design

The ADMM runs alternate the regression update, a sparse or consensus update, and the multiplier update. Compare RMSE on matching data splits and read the duality-gap curves from the separate barrier experiment as a stopping and convergence diagnostic.

![Illustration of the three repeating ADMM updates](admm-updates.png)

## Results and examples

Use the RMSE comparison for the regression experiment and read the duality-gap curves as the barrier parameter changes.

![Duality gap over Newton iterations for different barrier settings](result-10.png)

Duality gap over Newton iterations for different barrier settings · archived submission, page 10.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

NumPy, scikit-learn, matplotlib and pandas. The notebook generates the barrier examples; the Lasso input may be obtained from the course energy-efficiency archive.

## Data access

The Lasso experiment reads ENB2012_data.xlsx from the [UCI Energy Efficiency dataset](https://archive.ics.uci.edu/dataset/242/energy+efficiency). The barrier experiment generates its input matrices.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
- [report.pdf](report.pdf)
