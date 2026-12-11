# Predicting term-deposit subscriptions

A classification project that predicts whether a bank customer will subscribe
to a term deposit after a marketing campaign, using the bank-marketing data
from a Kaggle course competition.

**My role:** I built the project end to end: exploration, feature engineering,
modelling and evaluation. My collaborator, Barbara Amissah Sarkwah, reviewed
the code.

## What's in the notebook

[`Machine_learning_project.ipynb`](Machine_learning_project.ipynb)

- **Data:** 37,069 training rows and 4,119 test rows with client details
  (age, job, education), campaign history and economic indicators. No missing
  values.
- **Imbalanced target:** only 11.3% of customers subscribed, so models are
  judged by F1 score rather than accuracy.
- **Feature engineering:** numeric features plus one-hot encoded categorical
  features (job, marital status, education, contact, month and more).
- **Models compared:** k-nearest neighbours, logistic regression, stochastic
  gradient descent, naive Bayes, decision tree, random forest and gradient
  boosting, with grid and randomized hyperparameter search.
- **Diagnostics:** learning curves, bias and variance checks, and feature
  importance.
- **Resampling:** oversampling, undersampling and SMOTE to handle the class
  imbalance.

## Tools

Python, pandas, scikit-learn, matplotlib, seaborn, Jupyter.
