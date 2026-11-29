# Statistics and Evaluation

These questions test whether a candidate can measure honestly. Strong candidates connect metrics to decisions rather than reciting definitions.

## 11. When would you choose precision, recall, or F1?

**Difficulty:** Foundational

**Strong answer:**

Precision answers: of the cases I predicted positive, how many were actually positive? Recall answers: of the actual positive cases, how many did I find? F1 is the harmonic mean of precision and recall, useful as a compact summary when both matter and neither dominates completely.

The correct choice depends on costs. In cancer screening, missing a positive can be much worse than triggering follow-up, so recall matters heavily, though not infinitely. In a system that automatically blocks accounts, false positives can harm innocent users, so precision matters. Fraud review often has a fixed human capacity, making precision at a review volume more actionable than a generic F1 score.

A strong answer does not stop at the metric. It mentions threshold choice, class prevalence, cost ratios, and the operating constraint.

**Good follow-up:** Why can F1 hide an unacceptable operating point?

**What to listen for:** It compresses two different error types into one number and does not know their real-world costs.

## 12. When is ROC AUC misleading?

**Difficulty:** Intermediate

**Strong answer:**

ROC AUC measures ranking quality across thresholds using true positive rate and false positive rate. It can be misleading with severe class imbalance because the false positive rate denominator is huge. A tiny false positive rate can still produce many false positives, while the ROC curve continues to look attractive.

In imbalanced problems, precision-recall curves and PR AUC often communicate performance more honestly because precision directly reflects the positive class. ROC AUC also says nothing about calibration or whether a specific threshold is operationally useful. Two models can have similar AUC but very different value at the threshold you can actually afford.

I would report ROC AUC only alongside threshold-specific metrics, prevalence, and often a precision-recall view.

**Good follow-up:** Does a higher ROC AUC always mean higher business value?

**What to listen for:** No. Value depends on threshold, capacity, costs, calibration, and decision policy.

## 13. What is model calibration?

**Difficulty:** Intermediate

**Strong answer:**

A calibrated classifier produces probabilities that match observed frequencies. If the model says 0.8 for a group of cases, roughly 80 percent of those cases should be positive. Ranking quality and calibration are different: a model can rank cases well while producing probabilities that are systematically too high or too low.

Calibration matters when the probability itself drives a decision, price, risk limit, or downstream expectation. It matters less when only ranking matters. Common diagnostics include reliability diagrams and calibration error. Platt scaling, isotonic regression, or temperature scaling can improve calibration, but these methods should be fit on separate validation data to avoid leakage.

Calibration can also drift in production when prevalence or input distributions change, so it belongs in monitoring.

**Good follow-up:** Can a model have perfect calibration and poor discrimination?

**What to listen for:** Yes. Predicting the base rate for everyone can be calibrated but useless for ranking.

## 14. What is a p-value, really?

**Difficulty:** Intermediate

**Strong answer:**

A p-value is the probability, under a specified null hypothesis and model assumptions, of observing data at least as extreme as what was observed. It is not the probability that the null hypothesis is true, and it is not the probability that the result happened by chance in a simple colloquial sense.

Interpretation depends on the design. A small p-value can occur because the effect is real, assumptions are wrong, the test was inappropriate, or many hypotheses were examined. A large p-value does not prove the null; the study may simply be underpowered.

In practice I care about effect size, confidence intervals, experimental design, multiple comparisons, and practical significance. A p-value is one input, not a decision machine.

**Good follow-up:** Why is `p = 0.051` not meaningfully different in kind from `p = 0.049`?

**What to listen for:** The threshold is a convention; evidence is continuous and must be interpreted with uncertainty and design quality.

## 15. What is a confidence interval?

**Difficulty:** Foundational

**Strong answer:**

A confidence interval is a range constructed by a procedure that would contain the true parameter in a specified proportion of repeated samples under the assumptions, such as 95 percent of the time for a 95 percent interval. For a particular observed interval, the careful frequentist interpretation is procedural rather than "there is a 95 percent probability the parameter is in this exact interval."

Practically, it communicates uncertainty around an estimate. Wide intervals mean the data do not pin down the effect precisely. Narrow intervals can still be wrong if sampling, measurement, or model assumptions are bad.

I prefer reporting effect sizes with intervals over binary significance claims because they support better decisions.

**Good follow-up:** What does a narrow interval around a biased estimate tell you?

**What to listen for:** Precision does not fix bias. You can be precisely wrong.

## 16. What can invalidate an A/B test?

**Difficulty:** Advanced

**Strong answer:**

Common failure modes include broken randomization, sample ratio mismatch, interference between users, network effects, novelty effects, seasonality, unequal exposure, bots or fraud, instrumentation bugs, and stopping or peeking at results without a valid sequential method.

There are also design-level issues. If the treatment changes only a small part of the user journey, measuring a distant metric immediately may be underpowered. If treatment effects differ across user types, the average effect may hide important harm. If units interact, treating users as independent can bias both estimates and uncertainty.

A good experiment review asks: was assignment correct, was exposure correct, were metrics defined before launch, is the estimand clear, and does the result survive sanity checks?

**Good follow-up:** Why is peeking a problem?

**What to listen for:** Repeatedly checking and stopping when significant inflates false positive rates unless the method accounts for sequential monitoring.

## 17. Why do multiple comparisons matter?

**Difficulty:** Intermediate

**Strong answer:**

Every statistical test has some false positive risk. If you test many hypotheses, metrics, segments, or time slices, the probability that at least one looks significant by chance increases. This is the multiple comparisons problem.

The response depends on the goal. Confirmatory analysis should pre-specify primary hypotheses and control error rates using methods such as Bonferroni or false discovery rate procedures. Exploratory analysis can be less restrictive, but results should be labeled exploratory and validated on new data.

Multiple comparisons also appear in ML when evaluating many model variants, hyperparameters, and slices. Reusing the same validation data too aggressively creates adaptive overfitting even if no formal hypothesis test is run.

**Good follow-up:** Is correction always required?

**What to listen for:** Not mechanically. The right approach depends on confirmatory versus exploratory intent, decision cost, and whether independent validation is available.

## 18. What is the difference between statistical and practical significance?

**Difficulty:** Foundational

**Strong answer:**

Statistical significance means the observed effect is unlikely under the null model given the assumptions. Practical significance means the effect is large enough to matter for the decision. With enough data, a tiny and useless effect can be statistically significant. With little data, a potentially important effect may not reach statistical significance.

Decision-making requires effect size, uncertainty, cost, risk, and operational constraints. For example, a 0.02 percent conversion lift may be statistically detectable in a huge experiment but not worth engineering complexity. Conversely, a large but uncertain improvement in a safety metric may justify further investment even if the initial test is inconclusive.

**Good follow-up:** What would you report besides the p-value?

**What to listen for:** Effect size, confidence or credible interval, sample size, baseline rate, cost-benefit interpretation, and relevant subgroup behavior.
