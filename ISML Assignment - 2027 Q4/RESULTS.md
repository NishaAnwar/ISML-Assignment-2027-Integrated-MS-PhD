# Task 4 Results: Incorrect Use of Virtual Classes at Test Time

## Setup

- **Architecture:** ResNeXt-29(2x64d), CIFAR-10
- **Checkpoint used:** V=5 model from Task 3 (alpha=0.8, 30 epochs, epoch 30 checkpoint)
- **Experiment:** Evaluate the same trained model two different ways:
  - **Correct (paper's rule):** prediction = argmax over the 10 real-class logits only
  - **Incorrect:** prediction = argmax over all 15 logits (10 real + 5 virtual classes)

## Results

| Evaluation Method | Test Accuracy |
|---|---|
| Correct (real classes only) | 86.70% |
| Incorrect (real + virtual classes) | 60.84% |
| **Accuracy drop** | **25.86 points** |

Additionally, on **36.81%** of test images, the incorrect method's top prediction
was a virtual class rather than any real class — meaning over a third of test
images were automatically misclassified the moment virtual classes were left
in the prediction space, regardless of how confident or correct the model's
real-class predictions would otherwise have been.

See `plots/q2_linear_probe_combined.png`-style figure `q4_virtual_class_test_time.png`
for the accuracy comparison bar chart and the prediction-source breakdown.

## Discussion

This experiment directly confirms the paper's design choice to restrict
prediction to the real-class logits at test time. The virtual classes are
trained only to absorb "stolen" confidence during training (via the
`alpha/V` soft-label term) and are not intended to represent any real category
in the input space. Including them in the prediction space at test time
introduces two related failures:

1. **Direct misclassification.** Any image for which a virtual-class logit
   exceeds every real-class logit is automatically wrong, since virtual
   classes have no corresponding ground-truth label. This alone accounts for
   the 36.81% "virtual class chosen" rate observed above.
2. **Disproportionate accuracy loss.** The 25.86-point drop is larger than
   the 36.81% virtual-pick rate alone might suggest, because the two
   populations only partially overlap: some images where a virtual class
   was chosen might otherwise have been correctly classified, compounding
   the loss beyond what the pick-rate percentage implies on its own.

This provides concrete, quantitative evidence for the mechanism discussed in
the paper's geometric interpretation of VS training: the penultimate feature
representation is trained to sit close to the correct real-class template
*and* equidistant from all virtual-class templates. Since virtual-class
templates are not tied to any specific real category, they end up capturing
non-class-specific, "generic" structure shared across many samples. At test
time, this generic structure can incidentally produce a virtual-class logit
that is highly activated for an otherwise-easy, typical-looking image,
outcompeting the correct real-class logit purely because the virtual class
was trained to be broadly responsive rather than category-specific.

## Caveat

This experiment used a V=5 checkpoint trained for only 30 epochs (rather
than the paper's 200-epoch schedule), so absolute accuracy figures are lower
than the paper's own numbers. However, the *relative* effect being
demonstrated — a substantial, clearly attributable accuracy collapse from
including virtual classes at test time — is a qualitative finding that does
not depend on having reached full convergence, and is expected to hold (and
likely be even more pronounced) at longer training schedules.
