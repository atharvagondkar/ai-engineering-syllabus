---
title: PyTorch basics (tensors, training loop, transfer learning with a pretrained model) — literacy, not research
group: TRACK C — AI Engineering (builder track)
order: 134
---
# PyTorch basics (tensors, training loop, transfer learning with a pretrained model) — literacy, not research

> C3. Classical ML engineering [P1/L2–L3]

## Definition
PyTorch basics means working literacy with tensors, automatic differentiation, `nn.Module` models, data loading, the training loop, and transfer learning — taking a pretrained network and adapting it to a new task by replacing the final layer and fine-tuning some or all weights. The goal for an AI engineer is to read, modify, train, and debug such code confidently, not to design novel architectures.

## Intuition
A tensor is an n-dimensional array that remembers how it was computed, so gradients flow backward through operations automatically. Training is a loop: predict, measure error, backpropagate gradients, update weights, repeat. Transfer learning exploits the fact that a network trained on millions of images has already learned edges, textures, and shapes; your small dataset only needs to teach the final mapping to your classes, which is why a few thousand labelled examples can yield a strong model.

## How it works / Formal theory
Tensors have shape, dtype, and device (CPU/GPU); operations broadcast compatible shapes. `autograd` records operations on tensors requiring gradients and computes derivatives by reverse-mode differentiation. A model subclasses `nn.Module`, declaring layers in `__init__` and computation in `forward`. `Dataset` and `DataLoader` handle batching, shuffling, and parallel loading. The canonical loop:
```
for x, y in loader:
    optimizer.zero_grad()
    loss = loss_fn(model(x), y)
    loss.backward()      # compute gradients
    optimizer.step()     # update weights
```
Cross-entropy loss pairs with raw logits; softmax is inside the loss, not applied beforehand. Optimisers such as AdamW with learning-rate schedules and weight decay control updates. Transfer learning: load pretrained weights (for example a ResNet or Vision Transformer from torchvision, or a transformer from Hugging Face), freeze early layers, replace the head, train the head, then optionally unfreeze later layers with a smaller learning rate. Evaluation uses `model.eval()` and `torch.no_grad()` to disable dropout and batch-norm updates.

## Diagram

```text
+-------------------------------+
| Tensors + batches             |
+-------------------------------+
                |
                v
+-------------------------------+
| Forward pass                  |
+-------------------------------+
                |
                v
+-------------------------------+
| Loss                          |
+-------------------------------+
                |
                v
+-------------------------------+
| Backward gradients            |
+-------------------------------+
                |
                v
+-------------------------------+
| Optimizer step, repeat epochs |
+-------------------------------+
                |
              <-- repeat until stop condition / budget
```

## Worked example
Hypothetical: classifying 6,000 product photos into 12 categories. Training a small CNN from scratch reaches 71% validation accuracy and overfits within 15 epochs. A pretrained ResNet-50 with a new 12-class head, frozen backbone, trained for 5 epochs reaches 89%. Unfreezing the last block with one-tenth the head's learning rate for 5 more epochs reaches 92%. Training time on one GPU is under an hour, and the exported model serves at 25 ms per image. The lesson generalises: pretrained representations plus modest fine-tuning beat from-scratch training whenever labelled data is limited, which is most of the time.

## Comparisons & trade-offs
| Approach | Strength | Weakness | Use when |
|---|---|---|---|
| Train from scratch | Full control, no licence questions | Needs large data and compute | Huge proprietary datasets |
| Frozen backbone, train head | Fast, little overfitting | Features may not match domain | Small data, similar domain |
| Full fine-tuning | Best adaptation | Overfitting, catastrophic forgetting | Moderate data, careful LR |
| Gradual unfreezing | Stable adaptation | More hyperparameters | Best accuracy on small data |
| Classical ML on embeddings | Simple, strong baseline | No end-to-end adaptation | Very small labelled sets |
| API model instead | No training at all | Cost, latency, data exposure | Prototypes, generic tasks |

## Failure modes & traps
- **Forgetting `zero_grad()`:** gradients accumulate across batches, corrupting updates.
- **Training/eval mode confusion:** dropout and batch-norm behave differently; forgetting `model.eval()` makes validation noisy and wrong.
- **Applying softmax before cross-entropy:** double-softmax flattens gradients; pass raw logits.
- **Learning rate too high in fine-tuning** destroys pretrained features in the first epoch; use smaller rates for the backbone.
- **Data leakage via augmentation** applied before splitting, putting variants of one image in train and validation.
- **Shape/dtype/device mismatches:** the most common runtime errors; print shapes and keep tensors on one device.

## Interview follow-ups
**Q1: What does `loss.backward()` do?** Computes gradients of the loss with respect to every parameter requiring them, via reverse-mode autodifferentiation over the recorded graph.
**Q2: Freeze or fine-tune the backbone?** Freeze when data is small or domain is similar to pretraining; fine-tune later layers with low learning rate when more data or domain shift demands adaptation.
**Q3: Why is transfer learning so effective?** Early layers learn generic features reusable across tasks, so limited data only needs to fit the task-specific head.
**Q4: Validation accuracy fluctuates wildly. Checks?** Eval mode set, no augmentation on validation, consistent preprocessing, and enough validation examples for stable estimates.
**Q5: How do you serve the trained model?** Export to TorchScript or ONNX, or serve with a Python API; batch requests, pin versions, and monitor input distributions.

## Deep dive — derivations, edge cases and decision rules

**Mechanism: reverse-mode autodifferentiation and the memory bill.** For a scalar loss $\mathcal{L}$ computed through layers $h_1, h_2, \ldots, h_k$, the chain rule gives gradients by multiplying Jacobians backward from the loss:

$$\frac{\partial \mathcal{L}}{\partial \theta} = \frac{\partial \mathcal{L}}{\partial h_k} \frac{\partial h_k}{\partial h_{k-1}} \cdots \frac{\partial h_1}{\partial \theta}$$

Reverse mode is efficient precisely because the loss is scalar while parameters number in the millions: one backward pass yields every parameter's gradient at a cost comparable to a few forward passes, whereas forward mode would need one pass per parameter. The price is memory — activations from the forward pass are retained for the backward pass, so memory scales with batch size and layer widths, not just parameter count. Optimiser state adds its own bill: Adam keeps two moment estimates per parameter. With fp32 weights, gradients, and Adam moments, training state is roughly 16 bytes per parameter before activations. Transfer learning exploits the structure of the chain: early layers compute generic features whose gradients would mostly add noise on a small dataset, so freezing them sets those gradients to zero, shrinks the trainable parameter set to the head, and turns training into fitting a small, well-conditioned problem on fixed representations.

**Second worked example (hypothetical).** A pretrained backbone has 25.6 million parameters and a 2,048-dimensional feature output; a new 12-class head has $2{,}048 \times 12 + 12 = 24{,}588$ parameters, about 0.096% of the backbone. Full fine-tuning with Adam needs roughly $25.6\text{M} \times 16$ bytes $\approx 410$ MB of parameter, gradient, and optimiser state, plus activations; head-only training needs that state only for 24.6 thousand parameters — under half a megabyte — though activations for the frozen forward pass still cost memory unless features are precomputed once and cached. With 6,000 training images and batch size 32, one epoch is $\lceil 6{,}000/32 \rceil = 188$ optimiser steps, so 5 epochs give 940 updates. Sensitivity: batch size 128 cuts this to 47 steps per epoch and 235 updates over 5 epochs, often underfitting the head unless epochs or learning rate rise; batch size 8 gives 750 steps per epoch but noisier gradients and slower hardware utilisation. If the backbone is later unfrozen at one-tenth the head learning rate, the effective step size on pretrained features stays small enough to adapt without destroying them — raising it to the head's rate is the classic way to make validation accuracy collapse in the first epoch.

**Edge cases and failure modes.** Leaving the model in train mode during validation makes batch-norm use batch statistics and dropout stay active, so validation numbers fluctuate and do not reflect serving. Forgetting `zero_grad` accumulates gradients across batches, silently changing the effective batch size and learning rate. Preprocessing mismatch — different resize, crop, or normalisation constants between training and serving — degrades a good model without any error. Augmenting before the train/validation split leaks near-duplicates of validation images into training. Freezing the backbone but not its batch-norm statistics still lets small batches corrupt running averages. Class imbalance makes accuracy look fine while the minority class is never predicted. Labels misaligned with images after a shuffling bug train the model to chance while loss curves look merely slow.

**Decision rules.** Start head-only with a frozen backbone when labelled data is under roughly 10,000 examples or the domain resembles pretraining; unfreeze the last block only if validation plateaus and more capacity is justified. Use a backbone learning rate about one-tenth of the head's. Always pair `model.train()` and `model.eval()` with the phase, and disable gradient tracking for validation. Precompute frozen features when training many head variants — it converts each epoch into a tiny tabular problem. Track per-class recall, not only accuracy, whenever class frequencies differ by more than about 3:1. Sanity-check by overfitting a single batch to near-zero loss before any long run; if the loop cannot memorise 32 examples, the bug is in the loop, not the model.

### Sources
- [PyTorch autograd documentation](https://pytorch.org/docs/stable/autograd.html)
- [PyTorch transfer learning tutorial](https://pytorch.org/tutorials/beginner/transfer_learning_tutorial.html)

## Cheat sheet
- Tensor = array + gradient history; shapes, dtypes, devices must align.
- Loop: zero_grad → forward → loss → backward → step.
- Cross-entropy takes raw logits; no manual softmax.
- `model.train()` for training, `model.eval()` + `no_grad()` for evaluation.
- Transfer: pretrained backbone, new head, low LR for fine-tuning.
- Augment after splitting; validate on untouched data.

## Practical checklist
Reproduce a known result first — fine-tune a pretrained model on a public dataset — before applying the workflow to your own data, so environment and code errors surface separately from data problems. Log loss and accuracy per epoch for train and validation, and inspect misclassified examples rather than only aggregate scores. Save checkpoints with optimiser state and configuration so training can resume and results can be audited. Keep preprocessing identical between training and serving by sharing the transform code.
