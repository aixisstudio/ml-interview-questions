# Machine Learning Interview Questions

**English** | [Francais](README.fr.md) | [Espanol](README.es.md) | [Chinese](README.zh-CN.md) | [Japanese](README.ja.md) | [Russian](README.ru.md)

A practical interview preparation repository with 45 real machine learning questions and substantive model answers. The questions are organized by topic and difficulty, with emphasis on the reasoning a strong hiring manager listens for: tradeoffs, evaluation discipline, production awareness, and the ability to say what you do not know.

## How to use this repository

1. Answer the question aloud before reading the model answer.
2. State assumptions first. Strong candidates clarify the setting instead of memorizing one canonical answer.
3. Read the model answer, then rewrite it in your own words.
4. Use the follow-up prompt as a second round. Real interviews reward depth under pressure.
5. For coding questions, write runnable code. Do not stop at pseudocode.

## Difficulty labels

- **Foundational:** expected for junior ML, data science, and ML-adjacent engineering roles.
- **Intermediate:** expected for independent contributors who own models or pipelines.
- **Advanced:** expected for senior, staff, applied scientist, or ML system design rounds.

## Topic map

| Topic file | Questions | Focus |
|---|---:|---|
| [Fundamentals](questions/fundamentals.md) | 10 | Generalization, model families, leakage, imbalance, ensembles |
| [Statistics and evaluation](questions/statistics-and-evaluation.md) | 8 | Metrics, calibration, experimentation, uncertainty |
| [Deep learning](questions/deep-learning.md) | 10 | Optimization, architectures, transfer learning, transformers |
| [ML systems design](questions/ml-systems-design.md) | 8 | Fraud, ranking, monitoring, feedback loops, human review |
| [ML coding](questions/ml-coding.md) | 9 | Implementations, edge cases, complexity, testable pipelines |

## Complete question index

### Fundamentals

1. What is the bias-variance tradeoff?
2. What is overfitting, and how do you detect it?
3. How do L1 and L2 regularization differ?
4. What is the difference between generative and discriminative models?
5. What is the difference between parametric and nonparametric models?
6. Why do ensembles work?
7. How do you approach feature selection?
8. What is the curse of dimensionality?
9. How do you handle class imbalance?
10. What is data leakage?

### Statistics and evaluation

11. When would you choose precision, recall, or F1?
12. When is ROC AUC misleading?
13. What is model calibration?
14. What is a p-value, really?
15. What is a confidence interval?
16. What can invalidate an A/B test?
17. Why do multiple comparisons matter?
18. What is the difference between statistical and practical significance?

### Deep learning

19. Explain backpropagation without hand-waving.
20. Why do gradients vanish or explode?
21. Why does weight initialization matter?
22. Compare batch normalization and layer normalization.
23. Why does dropout help?
24. What inductive bias does a convolutional network have?
25. How does attention work in a transformer?
26. When does transfer learning fail?
27. What are embeddings?
28. Compare Adam and SGD with momentum.

### ML systems design

29. Design a recommendation system for a small product.
30. Design a fraud detection system.
31. Design a ranking system for search.
32. What is training-serving skew?
33. How do you monitor drift in production?
34. What is a feedback loop, and why is it dangerous?
35. How do you manage latency, quality, and cost tradeoffs?
36. When should a human stay in the loop?

### ML coding

37. Implement k-means clustering.
38. Implement logistic regression with gradient descent.
39. Implement cosine similarity carefully.
40. Write code to profile and impute missing values.
41. Write a pandas or SQL-style aggregation.
42. Implement weighted sampling without replacement.
43. Analyze training time complexity.
44. Debug a tensor shape mismatch.
45. Write tests for an ML pipeline.

## What a strong answer sounds like

A strong answer usually has five parts:

1. **Definition:** a precise explanation in plain language.
2. **Assumptions:** the regime where the answer applies.
3. **Tradeoff:** what improves and what gets worse.
4. **Measurement:** how you would know the answer is right in practice.
5. **Boundary:** a limitation, edge case, or reason the simple answer fails.

Example: instead of saying "use recall for fraud," say "I would optimize recall subject to an investigation capacity constraint, then choose a threshold using cost-weighted precision and recall rather than treating 0.5 as sacred."

## How interviewers should use these questions

- Do not reward exact memorized phrasing. Ask for examples, tradeoffs, and what the candidate would measure.
- Use coding questions to evaluate clarity and edge-case thinking, not syntax recall.
- Adapt system design questions to the scale of your product. A small-product answer should not sound like a hyperscale whiteboard exercise.
- Probe uncertainty. A candidate who can say "I would verify this" is often safer than one who confidently overclaims.

## License

MIT
