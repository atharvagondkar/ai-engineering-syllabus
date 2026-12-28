---
title: Neural networks concept (layers, weights, training, loss, gradient descent intuition)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 11
---
# Neural networks concept (layers, weights, training, loss, gradient descent intuition)

> B1. AI/ML foundations [P0/L2]

## Definition
A neural network is a parameterised function composed of layers: each layer computes weighted sums of previous activations plus biases, passed through a non-linear activation. Training adjusts weights to minimise a loss function via gradient descent, with gradients computed by backpropagation (chain rule). Depth = number of layers; width = units per layer; parameters = total weights and biases.

## Intuition
Each neuron is a soft pattern detector: it fires when its weighted combination of inputs crosses a threshold. Early layers detect simple patterns (edges, word fragments, velocity spikes), later layers compose them into abstractions (faces, intent, fraud rings). Non-linearity is essential: stacked linear layers collapse into one linear map, so without activations like ReLU, depth adds nothing. Training is landscape descent: loss is altitude, gradient is slope direction, learning rate is step size.

## How it works / Formal theory
```
Forward:  h = σ(Wx + b)  per layer;  output ŷ = softmax(W_L h + b_L) for classification
Loss:     cross-entropy −Σ y log ŷ   (classification) | MSE (regression)
Update:   θ ← θ − η·∇_θ L   (η = learning rate; Adam adapts per-parameter steps)
Backprop: ∂L/∂W = ∂L/∂h · ∂h/∂W, chained layer by layer from output to input
```
Mini-batch SGD (batch 32–1024) balances gradient noise and hardware utilisation. Key training machinery: weight initialisation (He/Xavier) to keep activation variance stable, normalisation (batch/layer norm), residual connections enabling very deep nets, dropout/weight decay for regularisation, learning-rate schedules (warmup + cosine decay), gradient clipping against explosion. Vanishing/exploding gradients plagued early deep nets; ReLU, residuals, and normalisation largely solved optimisation, shifting the bottleneck to data and compute. Universal approximation says a wide enough single hidden layer can approximate any continuous function — but depth gives exponential efficiency for compositional structure, which is why deep beats wide in practice.

Parameter counting matters for cost: a dense layer mapping 1024→4096 has ~4.2M weights; transformer blocks scale as ~12d² parameters for hidden size d. Inference FLOPs ≈ 2× parameters per token for dense models — the arithmetic behind LLM latency and pricing. Mixed precision (bf16/fp16) halves memory and speeds matmuls; quantisation to int8/int4 trades small accuracy loss for large serving savings.

## Diagram

```text
+------------------------+
| Input x                |
+------------------------+
             |
             v
+------------------------+
| Layers h=sigma(Wx+b)   |
+------------------------+
             |
             v
+------------------------+
| Loss vs target         |
+------------------------+
             |
             v
+------------------------+
| Backprop gradients     |
+------------------------+
             |
             v
+------------------------+
| Update weights, repeat |
+------------------------+
             |
           <-- repeat until stop condition / budget
```

## Worked example
Hypothetical: MLP for transaction fraud with 50 numeric features, hidden layers 128 and 64. Parameters: 50×128+128 + 128×64+64 + 64×1+1 ≈ 14,785 — tiny. Train on 2M transactions, batch 512, Adam lr 1e-3 with cosine decay, early stopping on validation PR-AUC. Result AUC 0.94 vs LightGBM 0.95: tabular, engineered features, boosting still ahead. Where the MLP earns its place: adding a text memo embedding (384-dim) and merchant embedding (64-dim) as inputs — inputs trees handle poorly — lifts AUC to 0.96. Lesson: neural nets win when raw/unstructured inputs need learned representations; they are not automatically superior on clean tabular data.

Regularisation and generalisation in networks deserve explicit attention: weight decay penalises large weights (equivalent to a Gaussian prior), dropout randomly zeroes activations during training forcing redundant representations, early stopping halts before memorisation, and data augmentation expands the effective dataset. Batch size interacts with generalisation — very large batches find sharper minima and may need LR scaling rules (linear scaling with warmup). For engineering interviews, also know the debugging order: verify data pipeline and label alignment, overfit a tiny batch, check loss at initialisation (≈ ln(num_classes) for cross-entropy, e.g. 2.30 for 10 classes), monitor gradient norms per layer, then scale up. A network that cannot overfit 100 examples has a bug; a network that only overfits has a data/regularisation problem.

## Comparisons & trade-offs
| Aspect | Logistic regression | MLP | Gradient boosting | Transformer |
|---|---|---|---|---|
| Boundary | Linear | Learned nonlinear | Piecewise-constant trees | Attention over sequences |
| Feature learning | None | Yes (tabular/embeddings) | Splits only | Yes (contextual) |
| Data appetite | Low | Medium–high | Low–medium | High / pretraining |
| Calibration | Naturally good | Needs checking | Needs calibration | N/A generative |
| Serving | Trivial CPU | CPU/GPU, small | CPU, ms | GPU, token-sequential |
| Interpretability | Coefficients | Low | SHAP/reason codes | Low |

## Failure modes & traps
Unscaled inputs wrecking optimisation; learning rate too high (loss diverges/NaN) or too low (plateau mistaken for convergence); training accuracy rising while validation degrades (overfitting — early stop, dropout, weight decay, more data); class imbalance with plain cross-entropy producing a model that never predicts the minority class (class weights, focal loss, threshold tuning); data leakage through normalisation statistics; deploying without fixing seeds/versions so results are irreproducible. Also silent shape bugs: broadcasting errors that train "successfully" on wrong tensors — assert shapes, overfit a tiny batch first as a sanity test (loss → ~0 on 100 examples) before full training.

## Interview follow-ups
**Q1. Why non-linear activations?** Without them, layer composition is a single linear map; non-linearity enables arbitrary function approximation and hierarchical features.
**Q2. Backpropagation in one line?** Chain rule applied backward: each parameter's gradient = upstream gradient × local derivative; computed efficiently layer by layer.
**Q3. Adam vs SGD?** Adam adapts per-parameter learning rates, robust default; SGD+momentum sometimes generalises slightly better in vision with careful tuning.
**Q4. Diagnose loss = NaN?** LR too high, exploding gradients, log(0), unscaled inputs; clip gradients, lower LR, check data.
**Q5. When MLP over boosting?** Unstructured inputs (text/image embeddings), very large data, smooth function structure, or multi-task representation sharing.

## Deep dive — derivations, edge cases and decision rules

### Why depth helps, and what backpropagation actually computes
A layer $a^{(l)}=\phi(W^{(l)}a^{(l-1)}+b^{(l)})$ is only an affine map if $\phi$ is linear, because a composition of affine maps collapses to one affine map; the nonlinearity is what lets successive layers carve the input space into regions with different local behaviour. For a ReLU network each unit is either on or off for a given input, so the whole network is piecewise linear, with the number of linear regions potentially growing exponentially in depth even at fixed width. That is the representational bargain: depth reuses intermediate features compositionally, at the price of a non-convex optimisation problem with no closed-form solution.

Training minimises an empirical risk plus a regulariser, $\mathcal{L}(\theta)=\frac{1}{N}\sum_i \ell(f_\theta(x_i),y_i)+\lambda\Omega(\theta)$. Backpropagation is not a learning rule in itself; it is an efficient way to evaluate $\nabla_\theta\mathcal{L}$ by reverse-mode automatic differentiation. Defining the error signal $\delta^{(l)}=\partial\mathcal{L}/\partial z^{(l)}$ where $z^{(l)}=W^{(l)}a^{(l-1)}+b^{(l)}$, the chain rule gives the recursion

$$\delta^{(l)}=\left(W^{(l+1)\top}\delta^{(l+1)}\right)\odot\phi'(z^{(l)}),\qquad \frac{\partial\mathcal{L}}{\partial W^{(l)}}=\delta^{(l)}a^{(l-1)\top}.$$

Reverse mode costs roughly one forward pass plus one backward pass, independent of the number of parameters, whereas finite differences would need one extra forward pass per parameter. This asymmetry is why models with $10^9$ parameters are trainable at all. Gradient descent then steps $\theta\leftarrow\theta-\eta\hat{g}$, where $\hat{g}$ is a minibatch estimate. Its noise is not merely a defect: the covariance of $\hat{g}$ scales as $1/B$ in batch size $B$, so small batches inject exploration that can escape sharp minima, while very large batches need learning-rate warmup and often generalise slightly worse at equal epochs.

### Second worked example (hypothetical): learning-rate sensitivity
Suppose, hypothetically, a fraud MLP has loss curvature along its stiffest direction $\lambda_{\max}=400$. Plain gradient descent on a quadratic is stable only for $\eta<2/\lambda_{\max}=0.005$, and progress along a flat direction with curvature $4$ then shrinks by a factor $1-\eta\cdot4=0.98$ per step at $\eta=0.005$, needing about $230$ steps to reduce that component a hundredfold. Raise $\eta$ to $0.02$ and the stiff direction multiplies by $|1-0.02\cdot400|=7$ each step: loss explodes within a few updates despite the flat direction improving faster. This condition-number argument explains three practical tools at once: feature standardisation (it compresses curvature spread), Adam-style per-coordinate rescaling (it approximates diagonal preconditioning), and gradient clipping (it caps the damage when a rare batch produces an enormous $\hat{g}$). If training loss oscillates with period two, suspect $\eta$ near the stability edge rather than a data bug.

### Edge cases and failure analysis
Dead ReLUs occur when a unit's pre-activation is negative for every training example, making $\phi'=0$ and its gradient exactly zero forever; a large negative bias update early in training can kill a substantial fraction of a layer. Vanishing gradients arise when $\prod_l \|W^{(l)}\|\,|\phi'|$ shrinks geometrically with depth, the sigmoid-era pathology that residual connections and normalisation largely fix by giving gradients an identity path. Exploding gradients are the same product exceeding one. Label noise sets a floor: with symmetric label flips at rate $\rho$, cross-entropy minimisation still recovers the right ranking for $\rho<0.5$ in simple settings, but predicted probabilities are systematically shrunk toward $0.5$, so calibration must be repaired afterwards. Finally, a network can fit random labels given enough capacity, so near-zero training loss proves memorisation capacity, not learning; only held-out performance discriminates.

### Decision rules
Use a neural network when inputs are unstructured or high-dimensional with compositional structure, data volume is at least tens of thousands of examples, or transfer from a pretrained model is available; prefer gradient-boosted trees for small tabular data, where they typically match accuracy with far less tuning. Diagnose before tuning: overfit one small batch to near-zero loss first — failure there means a bug, not a hyperparameter problem. If train and validation loss both plateau high, increase capacity or train longer; if they diverge, regularise, augment, or stop earlier. Keep $\eta$ the first knob you sweep, on a log scale, because most other choices are second-order relative to it.

### Sources
- Rumelhart, Hinton & Williams, "Learning representations by back-propagating errors", Nature 1986: https://www.nature.com/articles/323533a0
- PyTorch documentation, Automatic Differentiation mechanics: https://pytorch.org/docs/stable/notes/autograd.html

## Cheat sheet
- Layer: h=σ(Wx+b). Loss + gradient descent θ←θ−η∇L; backprop = chain rule.
- ReLU + residuals + norm made deep training practical; Adam is the default optimiser.
- Params dense layer = in×out; inference FLOPs ≈ 2×params/token (dense LLM).
- Sanity test: overfit 100 examples to near-zero loss before scaling training.
- Tabular clean data: boosting first. Raw text/image inputs: neural nets.
