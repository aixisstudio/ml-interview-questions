# Deep Learning

These questions test whether a candidate understands training dynamics and architecture choices well enough to debug real systems.

## 19. Explain backpropagation without hand-waving.

**Difficulty:** Intermediate

**Strong answer:**

Backpropagation is the chain rule applied efficiently to a computation graph. A neural network composes operations, so the derivative of the loss with respect to an early parameter depends on the path through later operations. During the forward pass we compute activations. During the backward pass we start with the derivative of the loss with respect to its output and propagate local gradients backward, reusing intermediate derivatives rather than recomputing them.

For a simple layer `z = Wx + b` followed by activation `a = f(z)`, the gradient with respect to `W` depends on the upstream gradient with respect to `z` multiplied by the input `x`. The gradient with respect to earlier inputs depends on `W` transposed times that upstream gradient. Exact forms depend on the operations, but the principle is local Jacobian multiplication.

Backpropagation is not a learning rule by itself. It computes gradients; an optimizer such as SGD or Adam uses those gradients to update parameters.

**Good follow-up:** Why is backpropagation more efficient than computing every parameter gradient independently?

**What to listen for:** Dynamic programming over shared intermediate derivatives; redundant computation is reused.

## 20. Why do gradients vanish or explode?

**Difficulty:** Intermediate

**Strong answer:**

In deep networks, gradients are products of many local derivatives. If those derivatives are consistently small, their product can shrink toward zero, making early layers learn very slowly. If they are consistently large, the product can grow rapidly, producing unstable updates.

Activation functions, initialization, network depth, recurrent unrolling, and normalization all influence this behavior. Saturating sigmoid or tanh activations can contribute to vanishing gradients because their derivatives become small in the tails. Poorly scaled recurrent weight matrices can produce either vanishing or exploding gradients over long sequences.

Mitigations include careful initialization, ReLU-like activations, residual connections, normalization, gradient clipping, appropriate learning rates, and architectures designed for stable signal propagation.

**Good follow-up:** Why does gradient clipping not solve vanishing gradients?

**What to listen for:** Clipping limits large updates; it does not create useful signal when gradients are nearly zero.

## 21. Why does weight initialization matter?

**Difficulty:** Intermediate

**Strong answer:**

Initialization affects the scale of activations and gradients at the start of training. If weights are too large, activations can saturate or explode. If they are too small, signals can shrink toward zero. Either failure can make optimization slow or unstable before learning has a chance to adapt.

Schemes such as Xavier or Glorot initialization and He initialization choose variance based on layer dimensions and activation functions. The goal is roughly preserving signal scale across layers. Initialization is especially important in deep networks and when normalization or residual connections are absent.

Initialization is not a substitute for architecture and optimization choices. Bad learning rates, bad data scaling, or unstable objectives can still destroy training.

**Good follow-up:** Why not initialize all weights to zero?

**What to listen for:** Symmetry: neurons in the same layer would compute identical functions and receive identical gradients, so they could not specialize.

## 22. Compare batch normalization and layer normalization.

**Difficulty:** Advanced

**Strong answer:**

Batch normalization normalizes activations using statistics computed across the batch dimension, usually per feature. Layer normalization normalizes within each individual example across features or hidden units. This difference matters operationally.

Batch normalization can work very well in convolutional networks with sufficiently large and stable batches, but it couples examples within a batch and creates a train-inference difference because inference uses running statistics. Small batches, distributed training inconsistencies, or highly nonstationary batch composition can be problematic.

Layer normalization does not depend on batch composition and is common in transformers and recurrent-style architectures. It is easier to reason about for sequence models and variable batching, though it is not universally superior.

The candidate should connect the choice to data shape, batch behavior, architecture, and deployment consistency rather than reciting that one is newer.

**Good follow-up:** Why can batch normalization behave differently in training and inference?

**What to listen for:** Training uses batch statistics; inference typically uses accumulated running statistics.

## 23. Why does dropout help?

**Difficulty:** Foundational

**Strong answer:**

Dropout randomly disables a fraction of activations during training, preventing the network from relying too heavily on any single co-adapted feature pathway. It can be interpreted as training many implicit subnetworks and averaging their behavior, though the exact ensemble interpretation has limits.

The practical effect is often reduced overfitting, especially in large fully connected networks. At inference time dropout is disabled and activations are appropriately scaled, depending on implementation convention.

Dropout is not a universal regularizer. It can hurt when data is scarce relative to noise, when training is already unstable, or in architectures where other normalization and augmentation methods dominate. Modern practice uses it selectively rather than automatically.

**Good follow-up:** Why should dropout not usually be active at evaluation time?

**What to listen for:** Evaluation should estimate the deterministic model's predictive behavior; random dropout adds noise unless explicitly doing Monte Carlo uncertainty estimation.

## 24. What inductive bias does a convolutional network have?

**Difficulty:** Intermediate

**Strong answer:**

Convolutional networks encode translation locality and parameter sharing. A convolution assumes local patterns matter and that the same detector can be useful across spatial positions. Weight sharing greatly reduces the number of parameters compared with connecting every input location to every hidden unit.

This inductive bias is powerful for images and other grid-like data because edges, textures, and local motifs are meaningful independent of exact position. Pooling, stride, and hierarchical composition add degrees of translation tolerance and increasing receptive fields.

The same bias can be inappropriate when spatial locality is weak, when exact global position matters, or when the input is not grid-like. Modern vision transformers relax some of this bias in exchange for data or pretraining scale.

**Good follow-up:** Does convolution give exact translation invariance?

**What to listen for:** Not exactly. It gives translation equivariance in feature extraction; architecture choices such as pooling and global aggregation affect invariance.

## 25. How does attention work in a transformer?

**Difficulty:** Intermediate

**Strong answer:**

Attention computes a context-dependent weighted mixture of value vectors. For each position, a query vector is compared with key vectors from positions in the context. Compatibility scores are scaled, normalized with softmax, and used as weights over value vectors. The output is a weighted sum of values.

Self-attention lets each token incorporate information from other tokens in parallel. Multi-head attention runs several attention operations with different learned projections, allowing different heads to capture different relations. Transformers combine attention with feedforward layers, residual connections, normalization, and positional information because attention itself does not inherently encode order.

The computational cost of naive full self-attention grows quadratically with sequence length, which is why long-context systems use sparse, local, approximate, or otherwise optimized attention variants.

**Good follow-up:** Why do transformers need positional information?

**What to listen for:** Attention over a set is permutation invariant without positional embeddings, positional encodings, or another ordering mechanism.

## 26. When does transfer learning fail?

**Difficulty:** Advanced

**Strong answer:**

Transfer learning fails when the source representation does not capture structure needed for the target task, when the target distribution differs too much, when fine-tuning overwrites useful features, or when the target dataset is so small or noisy that adaptation is unstable.

Examples include using natural image features for highly specialized scientific imagery, or using a general text model for a domain with very different terminology and label semantics. Negative transfer is possible when source-task biases actively mislead the target task.

Practical mitigations include evaluating a frozen-feature baseline first, using lower learning rates for pretrained layers, unfreezing gradually, augmenting target data carefully, and comparing against training from scratch when enough target data exists.

**Good follow-up:** Why might fine-tuning hurt even when the source task is related?

**What to listen for:** Catastrophic forgetting, overfitting small target data, mismatched preprocessing, or destroying general features with too high a learning rate.

## 27. What are embeddings?

**Difficulty:** Foundational

**Strong answer:**

Embeddings are dense vector representations learned so that distance or direction in vector space carries useful semantic or behavioral structure. Words, users, products, images, and documents can all be embedded. Instead of representing an item as a sparse ID, the model learns a vector that can be compared, clustered, retrieved, or consumed by downstream models.

Good embeddings depend on the training objective. A sentiment classifier's embeddings may emphasize sentiment; a retrieval model's embeddings emphasize similarity relevant to matching. Therefore, embedding quality is task-relative. Strong candidates ask how the embedding was trained and evaluate it on the downstream use rather than assuming vector similarity always means conceptual similarity.

Operational concerns include versioning, dimensionality, normalization, index freshness, and drift.

**Good follow-up:** Why can nearest neighbors in embedding space be wrong even with a good model?

**What to listen for:** Similarity metrics reflect the training objective; embedding spaces can have anisotropy, hubness, stale data, or missing context.

## 28. Compare Adam and SGD with momentum.

**Difficulty:** Advanced

**Strong answer:**

SGD with momentum updates parameters using a moving average of gradients. It is simple, memory-efficient relative to adaptive methods, and often generalizes well in large-scale vision training when tuned carefully. Its main burden is choosing and scheduling the learning rate.

Adam maintains running estimates of first and second moments of gradients and adapts the step size per parameter. It often converges quickly with less tuning, especially in sparse, noisy, or heterogeneous gradient settings. It is common for transformers and smaller experiments.

Adam is not universally better. It can sometimes converge to solutions with different generalization behavior, uses more optimizer state memory, and still requires sensible learning rates. In practice I choose based on the architecture, scale, prior evidence, and ability to tune. The optimizer choice should not be treated as a substitute for good data and validation.

**Good follow-up:** Why might a large model use AdamW instead of Adam?

**What to listen for:** AdamW decouples weight decay from the adaptive gradient update, making regularization behavior cleaner.
