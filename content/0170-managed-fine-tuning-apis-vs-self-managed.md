---
title: Managed fine-tuning APIs vs self-managed
group: TRACK C — AI Engineering (builder track)
order: 170
---
# Managed fine-tuning APIs vs self-managed

## Definition
Managed fine-tuning APIs let you upload data and receive a hosted tuned model from a provider, who runs training and serving. Self-managed fine-tuning means you run training (full or PEFT) on your infrastructure or rented GPUs and own the resulting weights and serving. The choice trades control, portability, and unit cost against operational burden, time-to-first-model, and access to base models that may only exist behind an API.

## Intuition
It is the build-versus-buy decision in miniature. Managed is a furnished apartment: move in today, rent forever, no structural changes. Self-managed is buying land and building: slower, your maintenance problem, but the asset is yours and the marginal cost of living there falls with time. Volume, data sensitivity, and how differentiating the model is should decide — not fashion.

## How it works / Formal theory
Compare on total cost over horizon T at volume N, plus constraints:

```text
managed:  training_fee + N × (hosted tuned-model per-token price)
self:     data eng + GPU training + serving fleet + on-call
          + N × (marginal compute per token)
constraints: data residency, base-model access, latency, audit,
             portability/exit cost, adapter vs full-weight control
```

Managed specifics to verify: which base models and methods (full vs LoRA) are offered, hyperparameter control, data retention and training-use terms, whether tuned weights are exportable (usually not), per-token pricing premium over base, rate limits, and region availability. Self-managed specifics: GPU access, training framework maturity, evaluation harness, serving stack, and the team hours that never appear in GPU invoices. A hybrid path is common: prototype managed to validate value, then self-host an open model once volume justifies it — provided the behaviour transfers.

## Diagram

```text
  managed fine-tuning API              self-managed
  upload data --> [provider trains]    your GPU cluster + training code
  call model id --> [provider serves]  you serve, patch, scale, secure
  + fast, no infra                     + control: weights, data, cost
  - lock-in, data leaves, per-token    - MLOps burden, idle GPU cost
  choose by: data sensitivity, volume, team capacity, exit cost
```

## Worked example
Hypothetical: a document-classification feature at 2M calls/month. Managed fine-tune: $300 training, tuned-model price $1.80 per 1k calls → $3,600/month. Self-managed 8B LoRA on reserved GPUs: training $120, serving fleet $950/month, marginal cost near zero at this volume, plus an estimated 0.2 engineer-month quarterly for maintenance. Self-managed saves roughly $2,500/month but took three weeks longer to production and needs on-call coverage. At 100k calls/month instead, managed costs $180/month and self-hosting's fixed fleet loses badly — volume flips the answer.

## Comparisons & trade-offs
| Dimension | Managed API | Self-managed |
|---|---|---|
| Time to production | Days | Weeks |
| Base models | Provider's, incl. closed frontier | Open weights you can run |
| Data control | Provider terms, regions | Full, incl. on-prem |
| Unit cost at scale | Per-token premium forever | Falls with utilisation |
| Portability | Weights usually locked in | Artefacts are yours |
| Ops burden | Minimal | Training + serving + on-call |

## Failure modes & traps
Lock-in discovered late: the tuned model cannot be exported, and behaviour does not transfer cleanly to an open model when prices change. Data terms skimmed — training data retained or used beyond your expectations. Managed hyperparameter limits preventing the recipe your evals demand. Self-managed costings that omit engineer time, idle GPUs, and incident response. Compliance surprises in both directions: managed regions not covering residency needs, or self-hosted logs failing audit requirements nobody scoped. And choosing self-managed for prestige at volumes where the fleet idles — the most expensive way to save money.

## Interview follow-ups
**Q: Decision framework?** A: Volume and horizon for unit economics, data sensitivity/residency, base-model requirements, team ops capacity, and exit cost.
**Q: What do you check in managed terms?** A: Data retention/use, weight export, regions, pricing premium, rate limits, deprecation policy for tuned models.
**Q: When prototype managed then migrate?** A: Validate value fast; migrate when volume makes unit economics decisive and behaviour transfers to an open model, verified by evals.
**Q: Hidden self-managed costs?** A: Engineer time, idle capacity, on-call, evaluation infrastructure, and GPU procurement delays.
**Q: Compliance angle?** A: Residency, audit trails, and data-processing agreements can veto either option regardless of cost.

## Implementation notes
Run the same evaluation set against managed and self-managed candidates; quality deltas of a point or two can outweigh cost deltas. Negotiate or at least model managed pricing at expected growth, including the tuned-model premium and any minimums. Keep training data and eval harnesses provider-independent from the start so migration remains possible — datasets in open formats, prompts and templates documented, no provider-specific features without a fallback. If self-managing, automate training and deployment pipelines before the second model, or each retrain becomes a manual project. Assign an owner for the model lifecycle either way: retraining cadence, regression evals, deprecation handling when providers retire base models. Document the decision with its volume assumptions and a revisit trigger — for example, re-evaluate if volume triples or provider pricing changes by 30%. Decisions with explicit triggers age better than decisions defended by habit.

A subtle managed-API consideration is evaluation access: some providers restrict logprobs, seed control, or batch inference for tuned models, which can limit the rigour of your regression testing and cascade designs. Check these details against your harness before committing data. On the self-managed side, GPU supply is a schedule risk as much as a cost: reserved capacity in the wrong region or GPU generation can strand a launch. Whichever route you choose, negotiate or design exit ramps early — exported data, portable evals, documented prompts — because leverage disappears after migration. The cheapest month-one option is frequently the most expensive year-two option once switching costs are priced in.

## Cheat sheet
- Managed: speed, closed bases, per-token premium, lock-in.
- Self-managed: control, portability, fixed costs, ops burden.
- Volume × horizon decides unit economics; constraints can veto.
- Keep data/evals portable whichever you choose.
- Set a revisit trigger tied to volume or pricing changes.
