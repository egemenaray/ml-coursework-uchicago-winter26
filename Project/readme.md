# Final Project: Predicting Mainstream Party Policy Shifts

**Author:** Egemen Aray
**Course:** MACS 33002 — Introduction to Machine Learning, Winter 2026

---

## Research Question

Can we predict whether mainstream European parties shift their policy positions — and in which direction — in response to far-right electoral success?

---

## Datasets

All raw data files are in [`data/`](data/).

| File | Description |
|---|---|
| `1999-2024_CHES_dataset_means.csv` | Chapel Hill Expert Survey trend file — party policy positions across 27 European countries, 1999–2024 |
| `view_election.csv` | ParlGov 2024 — national election results for European democracies (1900–2023), used to calculate far-right vote share |
| `far_right_changes.csv` | Processed dataset of far-right vote share changes matched to CHES waves |

---

## Approach

Instead of tracking a single policy dimension due to insufficient sample size, I pool five policy domains across all possible wave pairs into a single long-format dataset (~1,900 observations after merging):

- **Immigration** (`immigrate_policy`): 0 = liberal, 10 = restrictive
- **Redistribution** (`redistribution`): 0 = pro-redistribution, 10 = anti
- **EU Integration** (`eu_position`): 1 = strongly opposed, 7 = strongly in favor
- **Environment** (`environment`): 0 = prioritize environment, 10 = prioritize growth
- **GAL-TAN** (`galtan`): 0 = libertarian, 10 = authoritarian

Far-right parties are identified using a `left_right > 8.0` threshold (ParlGov 0–10 scale). Far-right vote share is aggregated by country-election and matched to CHES waves within a ±3 year window.

---

## Models

- **Random Forest Classifier** 
- **Logistic Regression**

Both models are tuned via `GridSearchCV`. Target variable is a three-class outcome: shift right, shift left, or no significant shift.

---

## Files

| File | Description |
|---|---|
| [`Final Project Notebook.ipynb`](Final%20Project%20Notebook.ipynb) | Full analysis: data prep, feature engineering, modeling, evaluation |
| [`Check In/Project Check In 2.ipynb`](Check%20In/Project%20Check%20In%202.ipynb) | Mid-project check-in 2 |
| [`Check In/Final Project Check In 3.ipynb`](Check%20In/Final%20Project%20Check%20In%203.ipynb) | Mid-project check-in 3 |

---

## Presentation

- **Slides:** [Google Slides](https://docs.google.com/presentation/d/129LVwGRpq1UqiUEyEjACNqn9yvZ8UxAD67YKOyGD3HY/edit?usp=sharing)
- **Video Presentation:** [Google Drive](https://drive.google.com/file/d/1_vXanH9KsVpCx5A4AQZqZKPrneJz8Mg5/view?usp=sharing)
