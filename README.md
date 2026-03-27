# MACS 33002 — Introduction to Machine Learning
### University of Chicago · Winter 2026

**Egemen Aray** · earay@uchicago.edu

---

This repository contains my coursework and final research project for MACS 33002, a graduate-level machine learning course in the [Masters in Computational Social Science](https://macss.uchicago.edu/) program at UChicago. The work spans the full supervised and unsupervised ML pipeline — from data preparation and feature engineering through model selection, hyperparameter tuning, and interpretive evaluation — applied to social science and text-analytic problems.

---

## Repository Structure

```
.
├── assignments/          # Four module-based lab assignments
│   ├── 01_eda/           # Exploratory data analysis (housing market)
│   ├── 02_tree_models/   # Decision trees & random forests (Spotify + health)
│   ├── 03_linear_text_classification/   # Linear models for NLP (IMDb)
│   └── 04_unsupervised_learning/        # Topic modeling & clustering (Reddit)
│
└── final_project/        # Capstone research project
    ├── data/             # CHES + ParlGov datasets
    ├── checkpoints/      # Mid-project check-in notebooks
    ├── final_project_notebook.ipynb
    └── presentation.pptx
```

---

## Final Project: Predicting Mainstream Party Policy Shifts in Response to Far-Right Electoral Success

> **Research Question:** Can we predict whether mainstream European parties shift their policy positions — and in which direction — in response to far-right electoral gains?

Using the [Chapel Hill Expert Survey (CHES)](https://www.chesdata.eu/) and [ParlGov](https://www.parlgov.org/) electoral data, I construct a long-format panel of ~1,900 party-wave observations spanning 27 European countries (1999–2024). I model a three-class outcome (shift right / shift left / no significant shift) across five policy domains: immigration, redistribution, EU integration, environmental policy, and the GAL-TAN dimension.

**Methods:** Random Forest Classifier · Logistic Regression · GridSearchCV · Feature importance analysis · Multi-class classification

📓 [Full notebook](final_project/final_project_notebook.ipynb) · 📊 [Slides](https://docs.google.com/presentation/d/129LVwGRpq1UqiUEyEjACNqn9yvZ8UxAD67YKOyGD3HY/edit?usp=sharing) · 🎥 [Video presentation](https://drive.google.com/file/d/1MeFiXqYkUMH2DMcfzre0njlnEtrc57kr/view?usp=sharing)

---

## Assignments

| # | Topic | Dataset | Key Methods |
|---|-------|---------|-------------|
| [01](assignments/01_eda/) | Exploratory Data Analysis | King County housing sales | Pandas, Seaborn, correlation analysis, distributional summaries |
| [02](assignments/02_tree_models/) | Tree-Based Models | Spotify tracks · smoker health data | Decision trees, Random Forest, feature importance, cross-validation |
| [03](assignments/03_linear_text_classification/) | Linear Models for Text Classification | IMDb movie reviews (50K) | Bag-of-words, TF-IDF, Logistic Regression, SGD, binary sentiment classification |
| [04](assignments/04_unsupervised_learning/) | Unsupervised Learning & Text Analysis | Reddit eating disorder posts | LDA topic modeling, k-means clustering, NLTK preprocessing |

See [`assignments/README.md`](assignments/README.md) for deeper summaries of each notebook.

---

## Skills & Tools

**Languages & Libraries:** Python · scikit-learn · pandas · NumPy · NLTK · Matplotlib · Seaborn · Graphviz

**Supervised Learning:** Decision Trees · Random Forests · Logistic Regression · SGD Classifier · GridSearchCV · cross-validation · precision/recall/F1 · confusion matrices

**Unsupervised Learning:** k-means clustering · LDA topic modeling · dimensionality reduction

**NLP:** Tokenization · stopword removal · TF-IDF · bag-of-words · sentiment classification

**Data:** Feature engineering · train/test splitting · class imbalance handling · merging longitudinal panel datasets

---

## Course Overview

MACS 33002 is a graduate-level introduction to machine learning with an emphasis on applications in the social and computational sciences. Topics include supervised classification and regression, model evaluation and selection, text-as-data methods, and unsupervised learning. The course is taught in Python using scikit-learn.
