# Code Smell-Based Uncertainty Prediction for Sustainable Software Evolution

This repository contains the research notebook for forecasting Shannon entropy associated with code smells across releases of three open-source Java projects: **ArgoUML, Ant, and Cassandra**. It compares 13 regression-model presets and evaluates predictions using regression metrics and statistical tests.

## Projects and code-smell categories

The experiments cover 31 releases in total:

| Project | Releases |
|---|---:|
| ArgoUML | 13 |
| Ant | 10 |
| Cassandra | 8 |

Five code-smell categories are considered: Complex Class, Class Data Should be Private, God Class, Long Method, and Spaghetti Code.

## Repository contents

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md
└── notebooks/
    └── Entropy_Prediction_13_Models.ipynb
```

The Excel dataset workbooks and the precomputed results workbook were supplied for this project but have **not yet been added to this GitHub repository**.

## Input data format

The notebook reads an Excel workbook containing a `Long format` sheet with these columns:

`Project, Version, Version order, Code smell, Count, Shannon entropy`

The supplied `Ant.xlsx` and `ArgoUML.xlsx` workbooks contain identical, complete `Long format` tables for all three projects (186 rows: five smell categories plus one Total row per release). Either workbook can be used as the notebook's input. Put one of them in the repository's `data/` directory.

The separate `Cassandra.xlsx` workbook is supplementary: its `Long format` sheet contains Cassandra's eight Total rows, while `Sheet2` contains the five smell-specific entropy values. The complete Cassandra smell-wise records are already present in the combined long-format table in `Ant.xlsx` and `ArgoUML.xlsx`.

## Analysis workflow

Open `notebooks/Entropy_Prediction_13_Models.ipynb` and run its cells from top to bottom.

1. **Part 1 – Aggregated entropy forecasting:** forecasts the total Shannon entropy for the next release.
2. **Part 2 – Code-smell-wise entropy forecasting:** forecasts entropy for each of the five smell categories.
3. **Part 3 – Hyperparameter tuning:** compares the MATLAB-style preset configurations with Grid Search, Random Search, and Bayesian optimisation.

The 13 model configurations are:

- **SVM:** Linear, Quadratic, Medium Gaussian.
- **GPR:** Rational Quadratic, Squared Exponential, Matérn 5/2, Exponential.
- **ANN:** Narrow, Medium, Wide, Bilayer, Trilayer, Optimizable.

Evaluation includes R², RMSE, MSE, and MAE. Statistical validation uses two-sample Kolmogorov–Smirnov, Chi-square homogeneity, and Anderson–Darling tests with significance level α = 0.025. The notebook uses a fixed random seed of 42.

## Running the notebook

Install the dependencies:

```bash
pip install -r requirements.txt
```

Place either `Ant.xlsx` or `ArgoUML.xlsx` in `data/`, then open Jupyter from the repository root:

```bash
jupyter notebook
```

The notebook automatically searches for `data/Ant.xlsx`, `data/ArgoUML.xlsx`, their root-directory equivalents, or `Table.xlsx`. It saves generated result tables and figures in the `results/` directory. The notebook can also run in Google Colab after the repository and its data workbook are made available in the Colab runtime.

## Results

The supplied workbook `results_with_and_without_tuning.xlsx` contains precomputed comparisons for the nine result categories/sheets documented in `data/README.md` and the notebook. This workbook is not yet committed to the repository; the notebook can regenerate results when run with the input data.

## Reproducibility

Model settings, lag configuration, cross-validation, tuning search spaces, and result-generation code are documented in the notebook. Because package versions and hardware can affect numerical optimisation, small differences may occur across environments.

## Scope

This repository accompanies research on uncertainty prediction through code-smell entropy across software releases. Please cite the associated research work when reusing the code or data; publication details can be added here when available.
