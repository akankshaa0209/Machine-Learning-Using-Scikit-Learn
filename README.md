# ML using Scikit-Learn

Concise examples and hands-on notebooks demonstrating common supervised and unsupervised machine learning workflows using scikit-learn.

## Contents

- Classification_with_Scikit_Learn.ipynb — classification algorithms and evaluation (logistic regression, k-NN, SVM, decision trees).
- Regression_with_Scikit_Learn.ipynb — regression algorithms and metrics (linear regression, ridge/lasso, decision tree regressor).
- Clustering_with_Scikit_Learn.ipynb — unsupervised learning (k-means, hierarchical clustering) and visualization.
- main.py — small runnable demo script that trains a model and shows example output.

## Requirements

- Python 3.8+
- scikit-learn
- pandas
- numpy
- matplotlib
- seaborn

Install the essentials with pip:

```bash
python -m pip install scikit-learn pandas numpy matplotlib seaborn
```

If you prefer using a single requirements file, create `requirements.txt` with the above packages and run:

```bash
python -m pip install -r requirements.txt
```

## Usage

Open and run the notebooks with Jupyter Notebook or JupyterLab:

```bash
jupyter lab
# or
jupyter notebook
```

Run the demo script (example):

```bash
python main.py
```

## Notebooks overview

- Classification_with_Scikit_Learn.ipynb — walkthroughs for train/test split, model selection, cross-validation, and classification metrics.
- Regression_with_Scikit_Learn.ipynb — examples of regression pipelines, diagnostics and error metrics.
- Clustering_with_Scikit_Learn.ipynb — clustering algorithms, silhouette analysis and cluster visualization.

## main.py

`main.py` contains a compact example showing how to load a dataset, train a scikit-learn estimator, and evaluate results from the command line. Edit or extend it to reproduce experiments from the notebooks.

