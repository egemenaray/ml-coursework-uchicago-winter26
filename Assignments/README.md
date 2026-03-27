# Assignments

Each assignment corresponds to a module in MACS 33002 and is implemented as a self-contained Jupyter notebook. The notebooks follow a consistent structure: research motivation → data overview → EDA → model implementation → evaluation → interpretation.

---

## 01 · Exploratory Data Analysis — Housing Market
📓 [`01_eda/eda_house_sales.ipynb`](01_eda/eda_house_sales.ipynb)

Hands-on introduction to the data analysis pipeline using a King County (Seattle area) housing sales dataset. Covers distributional summaries, outlier detection, correlation analysis, and visualization with Matplotlib and Seaborn. Emphasizes building intuition about feature relationships prior to modeling.

**Skills:** pandas, NumPy, Seaborn, feature distributions, correlation heatmaps

---

## 02 · Tree-Based Models — Music Popularity & Smoking Status
📓 [`02_tree_models/tree_music_popularity.ipynb`](02_tree_models/tree_music_popularity.ipynb)
📓 [`02_tree_models/tree_smoking_status.ipynb`](02_tree_models/tree_smoking_status.ipynb)

Two parallel applications of decision trees and random forests to classification problems in different domains.

**Music popularity** (`tree_music_popularity.ipynb`): Using a 114,000-track Spotify dataset with 21 audio features (tempo, energy, danceability, etc.), the task is to classify whether a song falls into a high-popularity tier. Explores feature importance, overfitting through tree depth, and the gains from ensemble methods.

**Smoking status** (`tree_smoking_status.ipynb`): Binary classification of smoker vs. non-smoker using 22 biological features (blood pressure, cholesterol, enzyme levels, etc.) from a Kaggle health dataset. Focuses on class-balanced evaluation and interpreting tree splits in a clinical context.

**Skills:** scikit-learn DecisionTreeClassifier/RandomForestClassifier, cross-validation, GridSearchCV, feature importance, precision/recall/F1, Graphviz tree visualization

---

## 03 · Linear Models for Text Classification — IMDb Sentiment
📓 [`03_linear_text_classification/imdb_sentiment_classification.ipynb`](03_linear_text_classification/imdb_sentiment_classification.ipynb)

Binary sentiment classification on 50,000 IMDb movie reviews. The notebook progresses through two text representation strategies (bag-of-words and TF-IDF) and two linear classifiers (Logistic Regression and SGD), demonstrating how representation choices interact with model performance. Includes a detailed error analysis of misclassified reviews.

The dataset is the canonical [Maas et al. (2011)](https://ai.stanford.edu/~amaas/data/sentiment/) benchmark, widely used in NLP research.

**Skills:** NLTK, CountVectorizer, TfidfVectorizer, Logistic Regression, SGDClassifier, ROC-AUC, confusion matrix, text preprocessing pipelines

---

## 04 · Unsupervised Learning — Reddit Eating Disorder Posts
📓 [`04_unsupervised_learning/reddit_eating_disorders.ipynb`](04_unsupervised_learning/reddit_eating_disorders.ipynb)

Text-analytic study of eating disorder communities on Reddit, using unsupervised methods to surface latent structure in user-generated content. The notebook applies LDA topic modeling and k-means clustering to distinguish recovery-oriented discourse from harmful or triggering content — a problem with direct implications for content moderation and public health research.

**Skills:** LDA (gensim/sklearn), k-means, NLTK tokenization, stopword filtering, n-gram analysis, temporal trend visualization
