# ML-GERON | Machine Learning Study & Practice

A hands-on learning repository for **Hands-On Machine Learning with Scikit-Learn and PyTorch** by Aurélien Géron. I use this space to work through the book's notebooks, understand the ML workflow, and document the reasoning behind model evaluation.

**Focus:** applying machine learning fundamentals, understanding why each step matters, and interpreting results rather than relying on a single score.

## Notebooks

| Chapter | Notebook | Topics |
| --- | --- | --- |
| 2 | [End-to-End Machine Learning Project](02_end_to_end_machine_learning_project.ipynb) | California housing price regression, data exploration, preprocessing, feature engineering, pipelines, model selection and tuning |
| 3 | [Classification](03_classification.ipynb) | MNIST digit classification, cross-validation, confusion matrices, precision, recall, F1, decision thresholds and ROC curves |
| 4 | [Training Models — Practice](Chapter_4_Practice.ipynb) | Synthetic linear regression, least squares, batch gradient descent, stochastic gradient descent with a decaying learning rate, `SGDRegressor`, polynomial regression, five-fold RMSE learning curves, Ridge (L2), Lasso (L1), Elastic Net (L1/L2), best-validation-model checkpointing with `partial_fit`, and binary logistic regression on Iris (probabilities and decision boundaries) |
| 5 | [Decision Trees — Practice](Chapter_5_Practice.ipynb) | Iris decision tree classification, Graphviz visualization, decision boundaries, class probabilities, Gini impurity and tree internals, `min_samples_leaf` regularization on synthetic moons, quadratic tree regression, and a standardized PCA feature-rotation pipeline |

**Chapter 5 saved example:** On a separately generated 1,000-sample moons dataset (noise 0.2, both training and evaluation generators use `random_state=42`), the unrestricted tree scored 90.1% accuracy and the tree with `min_samples_leaf=5` scored 91.8%. The trees trained on 150 generated samples; this is an illustrative comparison, not an independent benchmark.

## Featured exercise: MNIST digit-5 classification

**Objective:** distinguish handwritten digits that are 5s from all other digits using a binary classifier.

The classification notebook includes an SGD classifier, comparison with a Random Forest, and explanatory notes on precision, recall and the effect of changing the decision threshold.

### Saved results

The following results are from three-fold out-of-fold predictions on the MNIST training set for the SGD classifier. Each prediction is made by a model that did not train on that observation.

| Metric | Value |
| --- | ---: |
| Precision | 83.71% |
| Recall | 65.12% |
| F1 score | 73.25% |
| ROC AUC | 0.9605 |

**Confusion matrix** (rows = actual classes; columns = predicted classes):

| | Predicted not-5 | Predicted 5 |
| --- | ---: | ---: |
| Actual not-5 | 53,892 | 687 |
| Actual 5 | 1,891 | 3,530 |

The notebook also explores raising the decision threshold: at approximately 90% precision, recall drops to about 48%. This illustrates why model evaluation depends on the problem's objective. Fewer false positives may mean missing more actual positives.

These are saved textbook-based experiment outputs, not a fresh benchmark or results from the untouched test set.

## Skills covered

- **Data preparation:** train/test splitting, missing-value handling, categorical encoding, feature scaling and custom transformers.
- **Model training:** linear and polynomial regression (normal equation, least squares and gradient descent), Ridge, Lasso and Elastic Net regularization, L2-regularized SGD exercises, validation-based model checkpointing, logistic regression, SGD classification, decision tree classification and regression, tree-depth and leaf-size regularization, PCA feature rotation, and random forests.
- **Evaluation:** cross-validation, regression error, training/validation RMSE learning curves, validation-based epoch selection, class probabilities, decision boundaries, node impurity, a synthetic moons accuracy comparison, confusion matrices, precision/recall, F1 and ROC AUC.
- **ML workflows:** scikit-learn pipelines, hyperparameter search, error analysis and model persistence.

## Getting started

1. Open any notebook using the links above to view its code and saved outputs.
2. To run a notebook in Google Colab, open Colab's notebook picker, select **GitHub**, search for `rehanraja1/ML-GERON`, and choose the notebook from the `main` branch.
3. Follow the setup cells in the notebook and run the sections in order. The notebooks specify Python 3.10+ and scikit-learn 1.6.1+; dataset downloads require an internet connection.

The original Colab and Kaggle badges in the Chapter 2 and 3 notebooks lead to the author's upstream examples. The Chapter 4 and 5 Colab badges and the notebook links in this README lead to the copies in this repository.

## Attribution

This repository is a learning companion based on Aurélien Géron's book and its [official companion notebooks](https://github.com/ageron/handson-mlp). The original sample code, exercises and textbook examples are credited to the author; my focus is studying them and adding learning notes and explanations. This is not an independently authored implementation of the book's projects.
