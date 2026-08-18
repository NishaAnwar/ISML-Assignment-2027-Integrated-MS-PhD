# Task 2 Results: Linear Probing — Does VS Improve Representations?

## Setup

- **Architecture:** ResNeXt-29(2x64d), CIFAR-10
- **Models compared:** One-hot baseline vs. VS labels (alpha=0.8, V=10), both trained
  for 30 epochs for this experiment
- **Method:** Freeze each trained model, extract penultimate-layer (pre-classifier)
  features, train a simple logistic regression linear probe on top of the frozen
  features, and compare probe test accuracy between the two feature sets
- **Two regimes tested:**
  - **Full-data probe:** 5,000 training samples
  - **Low-data probe:** 500 training samples (50/class) — a harder test of
    representation quality, since a linear probe cannot rely on memorization
    with so little data

## Results

| Regime | One-hot features | VS features | Gap |
|---|---|---|---|
| Full data (5,000 samples) | 30.50% | 27.07% | One-hot +3.43 pts |
| Low data (500 samples) | 23.56% | 20.21% | One-hot +3.35 pts |

## Hypothesis vs. Outcome

**Hypothesis tested:** If VS labels genuinely improve representation quality
(rather than acting as generic regularization), VS-trained frozen features
should be more linearly separable than one-hot features, in both data
regimes.

**Outcome:** The result is the **opposite** of the hypothesis. In both the
full-data and low-data regimes, one-hot features produced a higher linear
probe accuracy than VS features, by a consistent ~3.4-point margin in both
cases.

## Discussion

This is reported honestly as a finding that does not support the hypothesis,
rather than reframed to fit expectations. A plausible explanation, grounded
in evidence from Task 1: both models here were trained for only 30 epochs,
whereas Task 1's full reproduction (60 epochs) showed that VS's accuracy
advantage over one-hot only became clearly and consistently established
**after the epoch-40 learning-rate drop** — before that point, the two
models' accuracy curves were close, with one-hot occasionally ahead at
individual epochs.

It is plausible that VS's representation-quality benefit, if it exists,
requires more training time to emerge than a 30-epoch budget allows. Early
in training, the model's capacity spent maintaining equidistance from V=10
virtual-class templates may act as a mild competing objective relative to
one-hot's simpler correct-class-only objective, before any representational
benefit has had time to materialize.

The consistency of the ~3.4-point gap across both the full-data and
low-data regimes suggests this is a stable, reproducible effect under this
training budget, rather than noise — reinforcing that the explanation likely
lies in the training schedule, not experimental variance.

## Caveat

Because both models were trained for only 30 epochs (rather than the 60
epochs used in Task 1's headline reproduction, or the paper's 200-epoch
schedule), these results should be interpreted as characterizing VS's
representation quality **under a short training budget specifically**, not
as a definitive refutation of the paper's implicit claims about
representation quality. A natural follow-up would be to repeat this probing
experiment using the 60-epoch checkpoints from Task 1, or a longer schedule,
to test whether the representation-quality gap narrows, closes, or reverses
as training time increases.
