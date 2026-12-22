# Code Smell-Based Uncertainty Prediction for Sustainable Software Evolution

This repository contains the data, analysis notebook, and model-comparison results for a study of **code-smell uncertainty across software releases**. The experiments use Shannon entropy to quantify the distribution of five code-smell types and apply regression models to estimate entropy in subsequent releases.

## Projects and data

The supplied datasets cover three open-source Java projects:

- **ArgoUML:** 13 releases
- **Ant:** 10 releases
- **Cassandra:** 8 releases

Five code-smell categories are analysed: Complex Class, Class Data Should be Private, God Class, Long Method, and Spaghetti Code. The Excel workbooks retain their original sheets and include the release-level data used for the analysis.

> Data note: the Ant and ArgoUML source workbooks each contain combined long-format rows for all three projects. The notebook selects the matching project's rows from each workbook. The Cassandra workbook's `Long format` sheet contains total-entropy rows only; the notebook reads its `Sheet2` table to load the five smell-specific entropy series and recomputes total entropy as their sum. Count values are not required for this Cassandra input.

## Repository structure

```text
.
├── data/
│   ├── Ant.xlsx
│   ├── ArgoUML.xlsx
│   ├── Cassandra.xlsx
│   └── README.md
├── notebooks/
│   └── Entropy_Prediction_13_Models.ipynb
├── results/
│   └── results_with_and_without_tuning.xlsx
├── requirements.txt
└── README.md
```

## Analysis workflow

The notebook includes three main parts:

1. **Aggregated entropy forecasting:** predicts release-wise total Shannon entropy.
2. **Code-smell-wise entropy forecasting:** predicts the entropy associated with each of the five smell categories.
3. **Hyperparameter tuning and comparison:** compares model presets with Grid Search, Random Search, and Bayesian Optimisation.

The 13 regression models are implemented using scikit-learn and cover Support Vector Regression (SVM/SVR), Gaussian Process Regression (GPR), and Artificial Neural Networks (ANN/MLP). The notebook reports R², RMSE, MSE, and MAE and includes KS, Chi-square, and Anderson–Darling statistical tests at α = 0.025. Consult the notebook for model configurations, cross-validation settings, and implementation details.

## How to run

### Google Colab

1. Open `notebooks/Entropy_Prediction_13_Models.ipynb` in Google Colab.
2. Make the repository's `data/` folder available to the notebook (for example, clone the repository in Colab).
3. Run all cells from top to bottom. The setup cell installs the required Python packages.

### Local Jupyter

From the repository root:

```bash
pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/Entropy_Prediction_13_Models.ipynb` and run all cells. Keep the `data/` directory in the repository structure.

Generated CSV files, figures, and the consolidated Excel workbook are saved in the repository's `results/` directory.

## Existing results workbook

`results/results_with_and_without_tuning.xlsx` contains nine sheets:

- `P1 without tuning`, `P2 without tuning`, and `P2 smell without tuning`
- `P1 with tuning`, `P2 with tuning`, and `P2 smell with tuning`
- `P1 tuned vs untuned` and `P2 tuned vs untuned`
- `Technique comparison`

These sheets contain the supplied precomputed comparisons. Re-running the notebook regenerates the results from the datasets and code.

## Reproducibility notes

- The notebook sets a fixed random seed (`42`) for stochastic model operations.
- The significance level for the implemented statistical tests is `0.025`.
- Hyperparameter tuning can be computationally intensive. Set `TUNE_FAST = True` in the tuning section for a reduced-budget run intended for quick checking; use the default setting for the full configured search.
- Results may vary slightly across library versions or execution environments.

## Scope

This repository provides research code and accompanying data/results for the experiments described above. It is not a production software-quality assessment tool. Please cite the associated research work when reusing these materials; add the final citation details here once publication metadata is available.
