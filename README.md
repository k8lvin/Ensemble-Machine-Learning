# Ensemble Machine Learning

A practical, notebook-based introduction to ensemble learning using scikit-learn (and XGBoost), with clear examples that move from single decision trees to stronger ensemble methods.

This project is designed as a learning resource for understanding:
- why ensembles usually outperform a single model,
- when to use bagging vs boosting,
- how model complexity affects underfitting/overfitting,
- and how to reason about bias vs variance in real workflows.

---

## Project Overview

The repository currently contains one main notebook:

- `ensemble_models.ipynb` — end-to-end walkthrough of core ensemble concepts, model training, and evaluation.

The notebook covers:
1. **Ensemble fundamentals**
   - Motivation for combining models
   - Common limitations of single models
2. **Main ensemble families**
   - Bagging
   - Boosting
   - Stacking (conceptual overview)
3. **Decision Trees**
   - Unconstrained tree behavior (overfitting)
   - Constrained tree behavior (better generalization)
4. **Random Forests**
   - Parallel tree learning on perturbed data
   - Aggregate prediction behavior
5. **Boosting methods**
   - Gradient Boosting
   - XGBoost classifier usage
6. **Bias–Variance tradeoff**
   - Interpreting model complexity and generalization

---

## Learning Goals

By working through the notebook, you should be able to:
- Explain the difference between **bagging** and **boosting**.
- Understand why random forests are typically more robust than a single decision tree.
- Diagnose signs of **underfitting** and **overfitting**.
- Compare model performance using train/test metrics.
- Build intuition for balancing bias and variance.

---

## Tech Stack

- Python 3.9+
- Jupyter Notebook
- NumPy
- pandas
- scikit-learn
- xgboost
- matplotlib (optional, for visualization if extended)

---

## Setup Instructions

### 1) Clone the repository

```bash
git clone <your-repo-url>
cd Ensemble-Machine-Learning
```

### 2) Create and activate a virtual environment (recommended)

**macOS/Linux**
```bash
python -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell)**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3) Install dependencies

If you already have a `requirements.txt`, use it:

```bash
pip install -r requirements.txt
```

Otherwise install core packages manually:

```bash
pip install jupyter numpy pandas scikit-learn xgboost matplotlib
```

### 4) Launch Jupyter

```bash
jupyter notebook
```

Open:
- `ensemble_models.ipynb`

---

## How to Use the Notebook Effectively

1. Run cells in order from top to bottom.
2. Observe training and test performance at each stage.
3. Compare unconstrained vs constrained trees to see overfitting behavior.
4. Compare single-tree performance with random forest and boosting methods.
5. Re-run with modified hyperparameters to see how bias/variance shifts.

Suggested experiments:
- Increase/decrease tree depth.
- Change number of estimators in random forest and boosting models.
- Compare performance stability across random seeds.

---

## Interpreting Results

When evaluating outputs in the notebook, focus on:
- **Generalization gap** (train score vs test score)
- **Model stability** across reruns
- **Performance gain** from ensembles over single models
- **Complexity tradeoffs** (accuracy vs interpretability/time)

---

## Common Pitfalls

- Very high training accuracy but weaker test accuracy usually indicates overfitting.
- Adding more complexity does not always improve real-world performance.
- Ensemble methods can improve accuracy but are often slower and less interpretable.

