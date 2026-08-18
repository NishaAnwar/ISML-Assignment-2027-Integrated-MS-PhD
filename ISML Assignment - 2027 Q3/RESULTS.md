# Task 3 Results: Ablation on Number of Virtual Classes (V)

## Setup Recap

- **Architecture:** ResNeXt-29(2x64d), CIFAR-10
- **Fixed:** alpha = 0.8, 30 epochs, LR dropped at epoch 20
- **Varied:** V in {5, 10, 20}

## Final Results

| V  | Final Test Accuracy |
|----|----------------------|
| 5  | 86.70% |
| 10 | 91.52% |
| 20 | 92.88% |

See `plots/q3_v_ablation_publication.png` for the accuracy-vs-V curve and the
full per-epoch training curves for all three settings.

## Comparison to the Paper

The paper's own V-ablation (Table 12) reports an **inverted-U pattern**:
accuracy rises as V increases toward K (the number of real classes), then
plateaus or slightly declines beyond V=K. Our results instead show a
**monotonic increase** across all three settings tested — V=20 is our
best-performing configuration, not V=10 (=K), and there is no sign yet of
a plateau or decline.

## Discussion

We attribute this deviation primarily to our **shortened training schedule**.
Our runs used 30 epochs total (LR dropped once, at epoch 20), compared to the
paper's 200-epoch schedule. The paper's V=K plateau/decline effect may only
emerge once the model has had sufficient time to fully exploit the additional
virtual classes; within a 30-epoch budget, more virtual classes may simply be
providing extra regularization capacity that has not yet saturated, rather
than reflecting the same V=K sweet-spot dynamic observed at 200 epochs.

This interpretation is supported by the training curves themselves: V=20's
test accuracy curve sits consistently above V=10's, which in turn sits above
V=5's, **throughout training** — not just at the final epoch. This suggests
V=20's advantage is not a late-stage overfitting artifact, but a consistent
effect present from early in training, which is itself an interesting
observation independent of whether it matches the paper's longer-schedule
result.

## Caveat

Because all three runs share the same reduced epoch budget, this ablation is
internally consistent (a fair comparison across V) even though it does not
reproduce the paper's absolute V=K optimum. A natural follow-up, time
permitting, would be to re-run this ablation with a longer schedule (e.g.
100+ epochs) to test whether the paper's plateau/decline pattern emerges
once training is allowed to fully converge.
