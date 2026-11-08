# Predicting Potentially Hazardous Asteroids Using Orbital Characteristics

Data Mining course project, Section 01, Fall 2026, by Joshua Young. It uses logistic regression to predict whether an asteroid is potentially hazardous.

## Files

| File | Purpose |
|---|---|
| `M2_Preprocessing.ipynb` | Milestone 2: EDA and preprocessing, as submitted |
| `M3_Baseline.ipynb` | Milestone 3: feature selection, first model run and roadblock check |
| `nasa.csv` | Raw data from [NASA Asteroids Classification on Kaggle](https://www.kaggle.com/datasets/lovishbansal123/nasa-asteroids-classification/data) |
| `requirements.txt` | Python libraries the notebooks use |

## Running the notebooks

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace M3_Baseline.ipynb
```
