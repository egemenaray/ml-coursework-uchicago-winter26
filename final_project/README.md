# Final Project: Predicting Mainstream Party Policy Shifts in Response to Far-Right Electoral Success

**Author:** Egemen Aray
**Course:** MACS 33002 — Introduction to Machine Learning, Winter 2026
**University of Chicago**

---

## Research Question

Can we predict whether mainstream European parties shift their policy positions — and in which direction — in response to far-right electoral success?

---

## Motivation

The electoral rise of far-right parties across Europe has provoked substantial debate about whether and how mainstream parties respond ideologically. The "contagion of the right" hypothesis predicts that mainstream parties shift rightward to compete for far-right voters, while alternative accounts predict they hold firm or move in the opposite direction. This project treats the question as a multi-class classification problem, asking whether machine learning models can identify systematic patterns in the relationship between far-right electoral performance and mainstream party policy change.

---

## Data

All raw data files are in [`data/`](data/).

| File | Description |
|---|---|
| `1999-2024_CHES_dataset_means.csv` | Chapel Hill Expert Survey (CHES) trend file — expert-coded party policy positions across 27 European countries, 1999–2024 |
| `view_election.csv` | ParlGov 2024 — national election results for European democracies (1900–2023), used to calculate far-right vote share |
| `far_right_changes.csv` | Processed dataset of far-right vote share changes matched to CHES waves |

---

## Approach

Rather than tracking a single policy dimension (where sample sizes are insufficient), I pool five policy domains across all possible CHES wave pairs into a single long-format dataset (~1,900 observations after merging):

| Domain | Variable | Scale |
|---|---|---|
| Immigration | `immigrate_policy` | 0 = liberal → 10 = restrictive |
| Redistribution | `redistribution` | 0 = pro-redistribution → 10 = anti |
| EU Integration | `eu_position` | 1 = strongly opposed → 7 = strongly in favor |
| Environment | `environment` | 0 = prioritize environment → 10 = prioritize growth |
| GAL-TAN | `galtan` | 0 = libertarian → 10 = authoritarian |

Far-right parties are identified using a `left_right > 8.0` threshold on ParlGov's 0–10 ideological scale. Far-right vote share is aggregated by country-election and matched to CHES waves within a ±3 year window. The target variable is a three-class outcome: **shift right**, **shift left**, or **no significant shift**.

---

## Models

- **Random Forest Classifier** — ensemble method; assessed for feature importance across policy domains and country-level predictors
- **Logistic Regression** — interpretable linear baseline; coefficients examined for directional effects

Both models are tuned via `GridSearchCV` with cross-validation. Evaluation uses macro-averaged F1, classification reports, and confusion matrices.

---

## Files

| File | Description |
|---|---|
| [`final_project_notebook.ipynb`](final_project_notebook.ipynb) | Full analysis: data preparation, feature engineering, modeling, evaluation, and interpretation |
| [`presentation.pptx`](presentation.pptx) | Final presentation slides |
| [`checkpoints/checkin_2.ipynb`](checkpoints/checkin_2.ipynb) | Mid-project check-in 2: data merging and initial EDA |
| [`checkpoints/checkin_3.ipynb`](checkpoints/checkin_3.ipynb) | Mid-project check-in 3: model prototyping and feature selection |

---

## Presentation

- **Slides:** [Google Slides](https://docs.google.com/presentation/d/129LVwGRpq1UqiUEyEjACNqn9yvZ8UxAD67YKOyGD3HY/edit?usp=sharing)
- **Video Presentation:** [Google Drive](https://drive.google.com/file/d/1_vXanH9KsVpCx5A4AQZqZKPrneJz8Mg5/view?usp=sharing)
