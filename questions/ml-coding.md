# ML Coding

These questions test implementation judgment. The exact syntax matters less than correctness, vectorization, edge cases, and testability, but candidates should be able to produce runnable code.

## 37. Implement k-means clustering.

**Difficulty:** Intermediate

**Strong answer:**

A credible implementation handles input validation, initialization, empty clusters, convergence, and distance computation. It does not need to be production-grade, but it should be clear and correct.

```python
import numpy as np

def kmeans(X, k, n_init=10, max_iter=300, tol=1e-4, seed=0):
    X = np.asarray(X, dtype=float)
    if X.ndim != 2:
        raise ValueError("X must be a 2D array")
    if not 1 <= k <= len(X):
        raise ValueError("k must be between 1 and the number of rows")

    rng = np.random.default_rng(seed)
    best = None

    for _ in range(n_init):
        centers = X[rng.choice(len(X), size=k, replace=False)].copy()
        previous_inertia = np.inf

        for _ in range(max_iter):
            distances = ((X[:, None, :] - centers[None, :, :]) ** 2).sum(axis=2)
            labels = distances.argmin(axis=1)
            inertia = distances[np.arange(len(X)), labels].sum()

            new_centers = centers.copy()
            for cluster_id in range(k):
                members = X[labels == cluster_id]
                if len(members):
                    new_centers[cluster_id] = members.mean(axis=0)
                else:
                    new_centers[cluster_id] = X[rng.integers(len(X))]

            shift = np.linalg.norm(new_centers - centers)
            centers = new_centers
            if abs(previous_inertia - inertia) <= tol * max(1.0, previous_inertia) or shift == 0:
                break
            previous_inertia = inertia

        if best is None or inertia < best[0]:
            best = (inertia, labels.copy(), centers.copy())

    return {"inertia": best[0], "labels": best[1], "centers": best[2]}
```

I would mention that k-means assumes roughly spherical clusters with comparable scale, is sensitive to initialization and feature scaling, and can produce poor results for categorical or highly elongated data. `n_init` matters because the objective is nonconvex.

**Good follow-up:** Why is accuracy against class labels usually the wrong evaluation for clustering?

**What to listen for:** Clustering is unsupervised and label permutations are arbitrary; evaluation depends on the downstream purpose.

## 38. Implement logistic regression with gradient descent.

**Difficulty:** Intermediate

**Strong answer:**

The key requirements are numerical stability, correct gradient shape, and a decision boundary explanation. Using the identity `logaddexp(0, z)` avoids overflow in the loss.

```python
import numpy as np

def sigmoid(z):
    return 1.0 / (1.0 + np.exp(-z))

def fit_logistic_regression(X, y, lr=0.1, epochs=2000, l2=0.0):
    X = np.asarray(X, dtype=float)
    y = np.asarray(y, dtype=float).reshape(-1)
    if X.ndim != 2 or len(y) != len(X):
        raise ValueError("X must be 2D and y must have one value per row")
    if not set(np.unique(y)).issubset({0.0, 1.0}):
        raise ValueError("binary logistic regression expects y in {0, 1}")

    n, d = X.shape
    Xb = np.column_stack([X, np.ones(n)])
    w = np.zeros(d + 1)

    for _ in range(epochs):
        logits = Xb @ w
        p = sigmoid(logits)
        grad = Xb.T @ (p - y) / n
        grad[:-1] += l2 * w[:-1] / n
        w -= lr * grad

    return w

def predict_proba(X, w):
    X = np.asarray(X, dtype=float)
    Xb = np.column_stack([X, np.ones(len(X))])
    return sigmoid(Xb @ w)
```

The model learns linear logits. Feature scaling matters because gradient descent can be slow when feature scales differ. In practice I would use a tested library for production, but implementing the algorithm demonstrates understanding of likelihood, gradients, and optimization.

**Good follow-up:** Why is logistic regression called regression when used for classification?

**What to listen for:** It models a continuous log-odds or probability-like quantity, then a threshold turns it into a classifier.

## 39. Implement cosine similarity carefully.

**Difficulty:** Foundational

**Strong answer:**

Cosine similarity is the dot product divided by the product of vector norms. A careful implementation handles zero vectors and supports matrices without unnecessary Python loops.

```python
import numpy as np

def cosine_similarity_matrix(A, B=None, eps=1e-12):
    A = np.asarray(A, dtype=float)
    B = A if B is None else np.asarray(B, dtype=float)
    if A.ndim != 2 or B.ndim != 2 or A.shape[1] != B.shape[1]:
        raise ValueError("A and B must be 2D arrays with the same number of columns")

    an = np.linalg.norm(A, axis=1, keepdims=True)
    bn = np.linalg.norm(B, axis=1, keepdims=True)
    A_unit = A / np.maximum(an, eps)
    B_unit = B / np.maximum(bn, eps)
    return A_unit @ B_unit.T
```

The decision for zero vectors should be explicit. Returning zero similarity is common, but it is a convention rather than mathematical truth because cosine is undefined for a zero vector. I would document the behavior and test it.

**Good follow-up:** Why is cosine common for embeddings?

**What to listen for:** It focuses on direction rather than magnitude, which is often desirable when vector length carries frequency or confidence artifacts.

## 40. Write code to profile and impute missing values.

**Difficulty:** Intermediate

**Strong answer:**

Missing-value handling depends on the mechanism and downstream model. A credible solution first profiles missingness and then applies a deliberate strategy inside a reproducible pipeline.

```python
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

def missing_report(df):
    report = pd.DataFrame({
        "missing_count": df.isna().sum(),
        "missing_rate": df.isna().mean(),
        "dtype": df.dtypes.astype(str),
        "unique_count": df.nunique(dropna=True),
    })
    return report.sort_values("missing_rate", ascending=False)

def build_imputation_pipeline(numeric_cols, categorical_cols):
    numeric_pipe = Pipeline([
        ("imputer", SimpleImputer(strategy="median")),
        ("scaler", StandardScaler()),
    ])
    categorical_pipe = Pipeline([
        ("imputer", SimpleImputer(strategy="most_frequent")),
        ("encoder", OneHotEncoder(handle_unknown="ignore")),
    ])
    return ColumnTransformer([
        ("numeric", numeric_pipe, numeric_cols),
        ("categorical", categorical_pipe, categorical_cols),
    ])
```

I would not blindly fill everything with zero. Zero can be a real value, an impossible value, or a strong false signal. I would also consider missingness indicators when absence itself is informative, while checking that the indicator is not leaking the target.

**Good follow-up:** Why must imputation be fit only on training data?

**What to listen for:** Imputation statistics are learned parameters; fitting them on all data leaks validation or test information.

## 41. Write a pandas or SQL-style aggregation.

**Difficulty:** Foundational

**Prompt:** Given transactions with `user_id`, `amount`, `category`, and `created_at`, compute per-user total spend, number of transactions, average amount, and most recent transaction date.

**Strong answer:**

```python
import pandas as pd

def summarize_transactions(df):
    required = {"user_id", "amount", "created_at"}
    missing = required.difference(df.columns)
    if missing:
        raise ValueError(f"missing columns: {sorted(missing)}")

    out = (
        df.groupby("user_id", dropna=False)
          .agg(
              total_spend=("amount", "sum"),
              transaction_count=("amount", "size"),
              average_amount=("amount", "mean"),
              most_recent_transaction=("created_at", "max"),
          )
          .reset_index()
    )
    return out.sort_values("total_spend", ascending=False)
```

A strong candidate discusses whether `amount` can be negative, whether refunds count, how time zones are normalized, and whether `created_at` is properly typed. The coding task is simple, but the questions reveal production awareness.

**Good follow-up:** How would you compute this over a rolling 30-day window?

**What to listen for:** Event-time correctness, sorting by time, window semantics, and avoiding future leakage when producing training features.

## 42. Implement weighted sampling without replacement.

**Difficulty:** Advanced

**Strong answer:**

A practical method is the Efraimidis-Spirakis key method. For each item draw `u` uniform in `(0, 1)`, compute key `u ** (1 / weight)`, and select the `k` largest keys. Positive weights are required.

```python
import numpy as np

def weighted_sample_without_replacement(items, weights, k, seed=None):
    items = list(items)
    weights = np.asarray(weights, dtype=float)
    if len(items) != len(weights):
        raise ValueError("items and weights must have the same length")
    if np.any(weights <= 0) or not np.all(np.isfinite(weights)):
        raise ValueError("weights must be positive and finite")
    if not 0 <= k <= len(items):
        raise ValueError("k must be between 0 and the number of items")

    rng = np.random.default_rng(seed)
    u = rng.random(len(items))
    keys = u ** (1.0 / weights)
    chosen = np.argsort(keys)[-k:]
    return [items[i] for i in chosen]
```

I would state the interpretation carefully. Higher weights increase selection priority, but exact inclusion-probability semantics can be subtle in weighted-without-replacement schemes. In production I would use a tested implementation appropriate to the statistical requirement.

**Good follow-up:** Why is repeated one-at-a-time sampling dangerous here?

**What to listen for:** It changes the effective inclusion probabilities and can introduce ordering artifacts unless the intended sequential procedure is explicitly desired.

## 43. Analyze training time complexity.

**Difficulty:** Intermediate

**Strong answer:**

Training cost depends on the algorithm. For linear regression solved with normal equations, forming or solving the system is often around `O(nd^2 + d^3)` for `n` rows and `d` features, depending on implementation. Gradient descent costs roughly `O(nd)` per iteration for dense data. A neural network batch costs approximately proportional to batch size multiplied by the number of multiply-add operations in forward and backward passes, with backward often a constant multiple of forward cost.

A strong answer connects asymptotic cost to actual bottlenecks: memory bandwidth, kernel efficiency, distributed communication, input pipeline stalls, and sparsity. Big-O analysis alone does not predict wall-clock time.

I would ask whether the interviewer means algorithmic complexity, one epoch, convergence to a target loss, or total experiment cost including hyperparameter search.

**Good follow-up:** Why can a theoretically faster method be slower in practice?

**What to listen for:** Constants, memory movement, implementation quality, hardware fit, parallelism, and convergence behavior.

## 44. Debug a tensor shape mismatch.

**Difficulty:** Foundational

**Prompt:** A PyTorch model fails with `mat1 and mat2 shapes cannot be multiplied (32x784 and 512x128)`. How do you debug it?

**Strong answer:**

The error says a matrix multiplication received incompatible inner dimensions. With batch size 32 and flattened image features 784, the first matrix is `(32, 784)`. The weight shape implied by the message expects input dimension 512, so there is a mismatch between the preprocessing or flattening layer and the first linear layer.

I would inspect shapes at the input, after flattening, and before the linear layer:

```python
print("input", x.shape)
x = torch.flatten(x, start_dim=1)
print("flattened", x.shape)
print("linear weight", model.fc.weight.shape)
```

Then I would verify the actual input dimensions. If images are `28 x 28`, flattened size is 784, so the layer should be `nn.Linear(784, hidden)` or the preprocessing should produce whatever dimension the model was designed for. I would not fix this by blindly reshaping data because silent corruption is worse than a loud shape error.

**Good follow-up:** Why print parameter shapes as well as activation shapes?

**What to listen for:** The mismatch is a contract problem between transformations and layer definitions; both sides must be inspected.

## 45. Write tests for an ML pipeline.

**Difficulty:** Intermediate

**Strong answer:**

ML tests should cover data contracts, transformations, model behavior, and reproducibility. I would not test only that code runs. I would test that output shape and schema are correct, invariants hold, edge cases are handled, and a fixed seed or artifact gives repeatable behavior where expected.

```python
import numpy as np
import pandas as pd

def test_prediction_output_shape_and_range(model, sample_features):
    predictions = model.predict_proba(sample_features)
    assert predictions.shape[0] == len(sample_features)
    assert np.all(predictions >= 0.0)
    assert np.all(predictions <= 1.0)

def test_pipeline_handles_missing_numeric_values(pipeline):
    row = pd.DataFrame([{
        "age": np.nan,
        "income": 50000.0,
        "country": "US",
    }])
    prediction = pipeline.predict(row)
    assert len(prediction) == 1

def test_training_is_reproducible_with_fixed_seed(train_fn, small_config):
    metrics_a = train_fn(small_config, seed=7)
    metrics_b = train_fn(small_config, seed=7)
    assert metrics_a["final_loss"] == metrics_b["final_loss"]
```

Exact equality may be unrealistic for GPU or distributed training, so tests should reflect the reproducibility contract. A strong answer also mentions golden datasets, schema tests, transformation unit tests, shadow data, and smoke tests for model artifacts.

**Good follow-up:** What should not be asserted in a unit test?

**What to listen for:** Broad claims such as exact model quality on changing production data. Quality evaluation belongs in validation and monitoring, not brittle unit tests.
