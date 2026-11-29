# ML Systems Design

These questions reward candidates who design decision systems, not just models. Strong answers include users, feedback, latency, evaluation, failure modes, and operations.

## 29. Design a recommendation system for a small product.

**Difficulty:** Intermediate

**Strong answer:**

I would first define the user action we want to support: discovery, completion, retention, purchase, or something else. For a small product, I would not start with a giant deep model. I would build a simple baseline using popularity by segment, recency-weighted co-occurrence, content similarity, or a small matrix factorization model if enough interaction data exists.

The system needs candidate generation, ranking, filtering, and evaluation. Candidate generation can be heuristic at first. Ranking can start with logistic regression or gradient-boosted trees using user, item, context, and interaction features. Filters handle eligibility, availability, safety, and deduplication.

Offline metrics include recall at k, precision at k, ranking quality, coverage, and diversity. Online evaluation matters because offline relevance does not guarantee better user behavior. I would monitor feedback loops, popularity concentration, cold-start performance, latency, and the distribution of recommended items.

**Good follow-up:** What is the simplest useful cold-start strategy?

**What to listen for:** Use content metadata, onboarding preferences, popularity within relevant segments, or contextual bandits only when the feedback infrastructure is ready.

## 30. Design a fraud detection system.

**Difficulty:** Advanced

**Strong answer:**

I would frame fraud detection as a cost-sensitive, adversarial, highly imbalanced decision system. The output is usually not a final verdict but a risk score feeding thresholds, review queues, step-up verification, or automated blocks.

Key design elements include precise label definitions, event-time correctness, entity resolution, feature freshness, streaming or near-real-time scoring, investigation capacity, and feedback quality. Labels are often delayed and incomplete because confirmed fraud is only observed after review or chargeback. That delay affects training and evaluation.

Model metrics should include precision at review capacity, recall at tolerated fraud loss, cost-weighted utility, calibration, and slice performance across customer groups. Monitoring must watch input drift, score drift, attack patterns, rule/model disagreement, appeal outcomes, and false positive harm.

A strong answer mentions adversarial adaptation: fraud behavior changes in response to defenses, so static validation is not enough. Backtesting, shadow deployment, controlled rollouts, and rapid feature update paths matter.

**Good follow-up:** Why is a very high recall target sometimes harmful?

**What to listen for:** It may overload reviewers or create unacceptable false positives; constraints and marginal costs determine the operating point.

## 31. Design a ranking system for search.

**Difficulty:** Advanced

**Strong answer:**

I would decompose search into retrieval, ranking, and post-processing. Retrieval finds a candidate set using lexical methods, embeddings, or hybrid retrieval. Ranking orders candidates using features about the query, document, user context, historical engagement, quality, freshness, and business constraints. Post-processing enforces diversity, deduplication, policy, and correctness constraints.

Training data can come from human relevance labels or implicit feedback, but clicks are biased by position and presentation. A strong answer discusses position bias, missing-not-at-random feedback, and methods such as inverse propensity weighting or randomized interventions where appropriate.

Evaluation should combine offline relevance metrics with online interleaving or controlled experiments. I would monitor latency, zero-result rate, query-type performance, diversity, freshness, and downstream success rather than clicks alone.

**Good follow-up:** Why are clicks not equivalent to relevance?

**What to listen for:** Presentation bias, attractiveness bias, position effects, and the fact that users can click and still fail to satisfy their intent.

## 32. What is training-serving skew?

**Difficulty:** Intermediate

**Strong answer:**

Training-serving skew occurs when the data or transformation logic used in training differs from what happens at inference. It can arise from separate feature pipelines, different join logic, time travel during training, inconsistent preprocessing versions, missing values handled differently, or feature freshness differences.

The result is often a model that performs well offline but poorly in production. Prevention includes shared feature definitions, versioned transformations, point-in-time correct training data, integration tests that compare training and serving features, and shadow or canary deployments.

When debugging, I compare raw inputs, transformed feature vectors, timestamps, missingness, categorical encodings, and model artifact versions between training and serving environments.

**Good follow-up:** Why is rewriting a training pipeline in a serving language risky?

**What to listen for:** Logic drift. Two implementations can diverge subtly through rounding, missing-value semantics, categorical ordering, or time-zone handling.

## 33. How do you monitor drift in production?

**Difficulty:** Intermediate

**Strong answer:**

I monitor at least four layers: input drift, prediction drift, performance drift, and system health. Input drift compares feature distributions with a reference window. Prediction drift watches score distributions and output rates. Performance drift requires labels or proxy outcomes, which may be delayed. System health includes latency, missing features, errors, and upstream schema changes.

Not every distribution shift is harmful. The key is whether the shift affects performance or decision quality. I therefore connect drift metrics to labeled outcomes and important user or transaction slices. Thresholds should reflect operational tolerance rather than generic statistical significance alone.

A useful monitoring system also has a response plan: investigate, retrain, recalibrate, roll back, adjust thresholds, or collect better labels. Dashboards without actions are decoration.

**Good follow-up:** Why can input drift remain stable while performance degrades?

**What to listen for:** Concept drift or relationship drift can change `P(y | x)` even when `P(x)` looks stable; labels or outcomes are necessary to see it.

## 34. What is a feedback loop, and why is it dangerous?

**Difficulty:** Advanced

**Strong answer:**

A feedback loop occurs when model outputs influence the data later used to train or evaluate the model. In recommendations, showing an item increases its chance of interaction, making it look more relevant. In fraud or lending, blocking a case prevents observation of what would have happened. In content moderation, enforcement changes user behavior and label availability.

Feedback loops are dangerous because they can reinforce initial biases, reduce exploration, hide counterfactual outcomes, and make offline metrics appear better while real diversity or fairness worsens.

Mitigations include controlled exploration, logging propensities, random holdouts, counterfactual evaluation, inverse propensity methods, causal analysis, and careful separation of model influence from organic behavior. The right answer is rarely "just retrain more often"; retraining can strengthen the loop.

**Good follow-up:** Why is a model trained only on accepted applicants unreliable for rejected applicants?

**What to listen for:** Outcomes for rejected applicants are missing or selectively observed, so the model lacks unbiased labels for that region.

## 35. How do you manage latency, quality, and cost tradeoffs?

**Difficulty:** Intermediate

**Strong answer:**

I start from the product requirement. A fraud decision at checkout may have a strict latency budget, while offline document analysis can use a larger model. Then I measure quality, latency, and cost as a frontier rather than pretending one metric dominates.

Techniques include smaller or distilled models, quantization, caching, batching, asynchronous processing, feature simplification, early-exit logic, routing easy cases to small models and hard cases to large models, and precomputation. Each technique has risks: caching can serve stale results, quantization can shift errors, and routing itself can become a model-dependent complexity.

A strong answer includes measurement at realistic load, tail latency rather than only averages, and quality evaluation after every optimization.

**Good follow-up:** Why is p99 latency often more important than mean latency?

**What to listen for:** User experience and downstream timeouts are driven by tail behavior; a fast average can hide frequent or severe slow requests.

## 36. When should a human stay in the loop?

**Difficulty:** Intermediate

**Strong answer:**

A human should stay in the loop when errors are costly or irreversible, labels are ambiguous, the model lacks sufficient evidence, distributions are changing quickly, or accountability requires review. Examples include medical triage, legal decisions, high-value financial actions, safety-critical moderation, and low-confidence edge cases.

Human-in-the-loop design is not just adding a reviewer. It requires clear escalation criteria, reviewer interfaces, time budgets, disagreement capture, audit trails, training for reviewers, and measurement of human-model interaction. Poorly designed review can create automation bias, alert fatigue, or inconsistent labels.

The goal is often selective automation: automate high-confidence low-risk cases, route uncertain or high-impact cases to humans, and use disagreement data to improve the system.

**Good follow-up:** What is automation bias?

**What to listen for:** Humans over-trusting model output and under-checking it, especially under time pressure or when the interface presents the recommendation as authoritative.
