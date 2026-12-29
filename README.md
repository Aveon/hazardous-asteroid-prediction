# Predicting Potentially Hazardous Asteroids Using Orbital Characteristics

Data Mining course project, Section 01, Fall 2026, by Joshua Young. It predicts whether an asteroid is potentially hazardous, with logistic regression as the baseline and a decision tree as the final model.

## Files

| File | Purpose |
|---|---|
| `MasterNotebook.ipynb` | Final project: cleaning, EDA, feature selection, baseline model, final model and leakage check |
| `Young_FinalProject_Report.pdf` | Final report |
| `Young_FinalProject_Report.tex` | LaTeX source for the report |
| `confusion_matrices.png`, `fig_rule_scatter.png` | Figures saved by the notebook and used in the report |
| `M2_Preprocessing.ipynb` | Milestone 2: EDA and preprocessing, as submitted |
| `M3_Baseline.ipynb` | Milestone 3: feature selection, first model run and roadblock check |
| `nasa.csv` | Raw data from [NASA Asteroids Classification on Kaggle](https://www.kaggle.com/datasets/lovishbansal123/nasa-asteroids-classification/data) |
| `requirements.txt` | Python libraries the notebooks use |

## Results

Scores on the 739 test asteroids, 115 of them hazardous:

| Model | Accuracy | Precision | Recall | F1 | False alarms | Missed |
|---|---|---|---|---|---|---|
| Logistic Regression (baseline) | 0.909 | 0.648 | 0.913 | 0.758 | 57 | 10 |
| Decision Tree, depth 2 (final) | 0.984 | 0.912 | 0.991 | 0.950 | 11 | 1 |

NASA's label is close to a rule on two of the features, Minimum Orbit Intersection and Absolute Magnitude. With those two removed, F1 falls to 0.38 for Logistic Regression and 0.39 for an unrestricted Decision Tree.

## Running the notebooks

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace MasterNotebook.ipynb
```
