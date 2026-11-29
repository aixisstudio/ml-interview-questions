# Fundamentals

These questions test whether a candidate understands generalization, model behavior, and the ways ML projects silently go wrong.

## 1. What is the bias-variance tradeoff?

**Difficulty:** Foundational

**Strong answer:**

Bias is error caused by a model class that is too restrictive for the problem. Variance is error caused by sensitivity to the particular training sample. A high-bias model underfits: it misses systematic structure even with abundant data. A high-variance model overfits: it fits noise and changes substantially when the training data changes.

The tradeoff is not a literal dial in every algorithm, but the idea is practical. Increasing model capacity often reduces bias and increases variance. More data, stronger regularization, better features, or simpler model classes can reduce variance. The right operating point depends on the cost of errors and the amount of data.

A strong answer mentions measurement: compare training and validation performance, use learning curves, and avoid selecting complexity based on the test set.

**Good follow-up:** If training error and validation error are both high, is more data always the answer?

**What to listen for:** The candidate recognizes that more data may not help if the model class or features cannot represent the signal.

## 2. What is overfitting, and how do you detect it?

**Difficulty:** Foundational

**Strong answer:**

Overfitting means the model learns patterns that do not generalize beyond the training data. It often appears as strong training performance and materially worse validation or test performance, but the deeper problem is unreliable performance under real deployment conditions.

Detection starts with a clean split that respects time, user identity, geography, or other natural grouping. Then compare training and validation curves, inspect performance across important slices, and repeat evaluation under cross-validation where appropriate. A single random split can hide leakage or group duplication.

Common mitigations include more representative data, simpler models, regularization, early stopping, dropout in neural networks, feature pruning, and better validation design. The best fix depends on why the model is overfitting.

**Good follow-up:** Can a model overfit even if cross-validation looks good?

**What to listen for:** Yes. Leakage, duplicated entities across folds, nonstationary production data, and tuning too aggressively on validation can all create misleading validation results.

## 3. How do L1 and L2 regularization differ?

**Difficulty:** Foundational

**Strong answer:**

Both penalize large coefficients, but they shape solutions differently. L1 penalizes the sum of absolute coefficient values and often produces sparse models because it can push coefficients exactly to zero. L2 penalizes the sum of squared coefficients and usually shrinks coefficients toward zero without making many exactly zero.

In practice, L1 can act as embedded feature selection, though correlated features may be selected somewhat arbitrarily. L2 is often more stable when many correlated features each contribute a little signal. Elastic net combines both penalties and is useful when the number of features is large and correlation is substantial.

Regularization strength is a hyperparameter. It should be selected with validation data or cross-validation, not chosen because it produces a preferred story.

**Good follow-up:** Why might L1 behave unstably with correlated features?

**What to listen for:** It may select one correlated feature over another based on small sample noise; L2 tends to spread weight across them.

## 4. What is the difference between generative and discriminative models?

**Difficulty:** Intermediate

**Strong answer:**

A discriminative model learns the conditional distribution of the label given the inputs, `P(y | x)`, or a decision boundary that approximates it. Logistic regression and most classifiers are discriminative. A generative model learns a model of how the data itself is generated, often `P(x, y)` or `P(x)`, and can in principle sample new examples or reason about likelihoods.

The distinction matters because it changes what the model can do. Generative models can support density estimation, simulation, missing-data reasoning, or anomaly detection, but they may spend capacity modeling parts of `x` irrelevant to the label. Discriminative models often perform better for pure classification when labeled data is sufficient.

The boundary is blurrier in modern ML. Large language models are generative models of text but can be adapted to discriminative tasks.

**Good follow-up:** Why can a generative classifier outperform a discriminative classifier with very little data?

**What to listen for:** Strong modeling assumptions or structure can reduce variance when data is scarce, though wrong assumptions increase bias.

## 5. What is the difference between parametric and nonparametric models?

**Difficulty:** Intermediate

**Strong answer:**

Parametric models assume a fixed functional form with a finite number of parameters, such as linear regression. Nonparametric models allow effective complexity to grow with the data, such as k-nearest neighbors, kernel methods, or many tree-based methods. Nonparametric does not mean "no parameters"; it means complexity is not fixed in the same way.

Parametric models are often easier to interpret, require less data, and are computationally cheap, but they can underfit when the assumption is wrong. Nonparametric models can represent flexible relationships but may need more data, careful validation, and more compute.

In practice, the more useful question is: what assumptions does the model make, how does complexity scale, and how sensitive is performance to sample size?

**Good follow-up:** Is a deep neural network parametric or nonparametric?

**What to listen for:** Usually parametric because it has a fixed finite parameter count, though very large networks can behave in highly flexible ways.

## 6. Why do ensembles work?

**Difficulty:** Intermediate

**Strong answer:**

Ensembles combine multiple imperfect models so their errors partially cancel. Bagging methods such as random forests train models on resampled data and average them, reducing variance. Boosting trains models sequentially to correct residual errors, often reducing bias as well as variance. Stacking trains a meta-model to combine base-model predictions.

They work best when base models are diverse and individually better than random. Diversity can come from different data samples, features, algorithms, hyperparameters, or random seeds.

The costs are real: more compute, harder debugging, less interpretability, more complicated deployment, and sometimes diminishing returns. In production, the incremental metric gain should justify the operational complexity.

**Good follow-up:** Why does averaging identical models trained on identical data usually not help much?

**What to listen for:** Their errors are correlated; ensembles benefit from diverse errors.

## 7. How do you approach feature selection?

**Difficulty:** Intermediate

**Strong answer:**

I start by asking whether a feature would be available at prediction time and whether it is causally or operationally meaningful. Then I use a combination of domain review, missingness and leakage checks, univariate screening as a weak signal, model-based importance, and validation performance.

Feature selection methods fall into three broad families: filter methods score features independently, wrapper methods evaluate subsets by training models, and embedded methods perform selection during training, as with L1 regularization. Each has tradeoffs in cost and stability.

The most important discipline is to perform selection inside cross-validation. Selecting features using all the data before splitting leaks information and inflates validation results. I also care about operational stability: a feature that is expensive, fragile, or unavailable in production may not be worth a small offline gain.

**Good follow-up:** Why are feature importances not proof of causality?

**What to listen for:** Importance reflects predictive association in a particular model and dataset, not intervention effects.

## 8. What is the curse of dimensionality?

**Difficulty:** Foundational

**Strong answer:**

As dimensionality grows, the volume of the feature space grows so quickly that data become sparse. Points that seemed close in low dimensions become far apart, neighborhoods become less meaningful, and the amount of data needed to maintain the same density grows extremely fast.

This affects distance-based methods particularly strongly, but it also increases overfitting risk and computational cost for many methods. High-dimensional data is not automatically bad. Text embeddings, for example, can work well because the geometry and training procedure are appropriate. The problem is naive intuition from low-dimensional spaces.

Mitigations include feature selection, dimensionality reduction, regularization, domain structure, and using models designed for the data type.

**Good follow-up:** Why does k-nearest neighbors often degrade in high dimensions?

**What to listen for:** Distances become less contrastive, so nearest neighbors are not meaningfully nearer than other points.

## 9. How do you handle class imbalance?

**Difficulty:** Foundational

**Strong answer:**

First, I stop using accuracy as the primary metric. With a 1 percent positive rate, predicting the majority class gives 99 percent accuracy while being useless. I examine precision, recall, PR AUC, cost-sensitive utility, calibration, and operational constraints.

Modeling options include class weights, threshold tuning, resampling the training data, focal loss in some settings, or anomaly detection methods when positives are extremely rare. Threshold selection is often the highest-value intervention because it directly reflects the cost of false positives and false negatives. Oversampling and undersampling should happen only inside the training fold, never before splitting.

I also ask whether the data process can be changed. Better labels, active learning, or enrichment of high-risk cases may help more than algorithmic tricks.

**Good follow-up:** Why can SMOTE create problems?

**What to listen for:** It interpolates synthetic examples that may not represent real minority cases, can overlap with majority regions, and must be applied only to training folds.

## 10. What is data leakage?

**Difficulty:** Foundational

**Strong answer:**

Leakage means information that would not be available at prediction time influences training or evaluation. It can be obvious, such as including the target as a feature, or subtle, such as scaling data before splitting, using future transactions to predict the present, or having the same customer appear in both train and test.

Leakage is dangerous because offline metrics can look excellent while production performance collapses. Prevention requires understanding data generation, defining the prediction timestamp precisely, splitting by time or entity when appropriate, and fitting preprocessing only on training data.

When a result looks too good, I treat leakage as a leading hypothesis. I inspect feature availability timestamps, duplicates, join logic, target construction, and validation design before celebrating the model.

**Good follow-up:** Is using the test set for final model selection leakage?

**What to listen for:** It is test-set contamination. The test set no longer gives an unbiased estimate if it informs modeling decisions.
