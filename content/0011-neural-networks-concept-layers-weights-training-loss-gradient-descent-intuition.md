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

## Cheat sheet
- Layer: h=σ(Wx+b). Loss + gradient descent θ←θ−η∇L; backprop = chain rule.
- ReLU + residuals + norm made deep training practical; Adam is the default optimiser.
- Params dense layer = in×out; inference FLOPs ≈ 2×params/token (dense LLM).
- Sanity test: overfit 100 examples to near-zero loss before scaling training.
- Tabular clean data: boosting first. Raw text/image inputs: neural nets.
