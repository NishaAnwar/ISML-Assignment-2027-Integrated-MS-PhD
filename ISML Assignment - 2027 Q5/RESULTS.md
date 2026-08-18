# Task 5 Results: Error Analysis on 20 Misclassified Test Samples

## Setup

- **Model:** ResNeXt-29(2x64d), VS labels, V=5, alpha=0.8, 30 epochs (Task 3 checkpoint)
- **Overall test performance:** 86.70% accuracy (real-class-only evaluation)
- **Total misclassified:** 1,330 out of 10,000 test images (13.30% error rate)
- **Selection method:** 10 highest-confidence wrong predictions (model was very
  sure but incorrect) + 10 randomly sampled additional errors, for a mix of
  the most diagnostic failures and a representative general sample

## The 20 Samples

| # | True | Predicted | Confidence | Likely cause |
|---|------|-----------|------------|--------------|
| 1 | cat | ship | 100.0% | Unusual composition / possible label noise |
| 2 | cat | frog | 99.9% | Ambiguous pose, green background blending |
| 3 | cat | frog | 99.7% | Highly unusual crop/angle, near-unrecognizable |
| 4 | ship | airplane | 99.7% | Class confusion (man-made vehicle shapes) |
| 5 | cat | dog | 99.5% | Cat/dog visual confusion |
| 6 | dog | deer | 99.3% | Quadruped silhouette confusion |
| 7 | cat | dog | 99.2% | Cat/dog visual confusion |
| 8 | truck | automobile | 99.0% | Fine-grained vehicle subclass ambiguity |
| 9 | automobile | truck | 98.9% | Fine-grained vehicle subclass ambiguity |
| 10 | automobile | truck | 98.6% | Fine-grained vehicle subclass ambiguity |
| 11 | frog | cat | 58.4% | Genuine ambiguity, camouflage/low contrast |
| 12 | horse | deer | 57.9% | Quadruped silhouette confusion |
| 13 | horse | bird | 61.2% | Atypical pose (rearing) distorts silhouette |
| 14 | dog | deer | 94.2% | Atypical pose (jumping) distorts silhouette |
| 15 | bird | frog | 29.1% | Genuine low-confidence uncertainty |
| 16 | deer | bird | 67.6% | Partial/cropped body, ambiguous shape |
| 17 | dog | cat | 64.4% | Cat/dog visual confusion |
| 18 | dog | cat | 49.6% | Near coin-flip; highly ambiguous image |
| 19 | dog | cat | 92.6% | Cat/dog visual confusion |
| 20 | airplane | truck | 66.4% | Low image quality, ambiguous silhouette |

## Patterns Observed

**1. Cat/dog confusion is the single largest category (5 of 20 samples: #5, 7, 17, 18, 19).**
This matches CIFAR-10's well-documented reputation as the dataset's hardest
class pair — cats and dogs share similar low-resolution silhouettes, fur
textures, and poses at 32x32 resolution, making them genuinely difficult to
separate even for humans in some cases. This is a **class confusion**
failure mode: the classes are inherently close in visual feature space, not
a model-specific weakness.

**2. Vehicle subclass confusion (3 of 20 samples: #8, 9, 10) — truck vs. automobile.**
Both directions of confusion appear, suggesting a genuinely blurry decision
boundary rather than a directional bias. Pickup trucks and vans in
particular sit ambiguously between the two categories even by human
judgment, making this a **class confusion / ambiguous sample** issue rooted
in the dataset's category definitions rather than a model deficiency.

**3. Quadruped/silhouette confusion (4 of 20 samples: #6, 12, 14, 16) — dog/deer, horse/deer, horse/bird, deer/bird.**
These errors cluster around four-legged animals whose low-resolution
silhouettes can resemble one another, especially in atypical poses (e.g.,
#13 and #14 involve animals rearing or jumping, distorting their usual
recognizable outline). This points to **limited model capacity at low
resolution** combined with **ambiguous/atypical samples** — the 32x32 input
size limits how much fine-grained texture and proportion information is
available to disambiguate visually similar body shapes.

**4. Genuinely low-confidence errors (#11, 12, 13, 15, 18, 20, all under ~68% confidence).**
Unlike the high-confidence errors above, these show the model itself was
uncertain, not confidently wrong. This is actually a reassuring sign of
reasonable calibration: on hard/ambiguous inputs, the model hedges rather
than committing strongly to an incorrect answer. Sample #15 (bird, predicted
frog at only 29.1%) is a clear ambiguous sample where the model essentially
could not confidently pick any class.

**5. High-confidence, likely data-quality-driven errors (#1, #2, #3).**
Samples #1 and #3 in particular show unusual image compositions (a possible
photo-within-a-photo framing for #1, and an almost unrecognizable circular
texture for #3) that make the "cat" label difficult to justify even on
visual inspection. These may reflect CIFAR-10's known label noise / unusual
image curation rather than a genuine model failure — a caveat worth noting
whenever a misclassification is both high-confidence and visually
inexplicable.

## Summary

Across the 20 samples, failures cluster into four broad causes, matching the
categories suggested in the assignment:

- **Class confusion** (cat/dog, truck/automobile, quadruped mix-ups) — the
  dominant cause, affecting roughly 60% of the sampled errors, and largely
  attributable to genuine visual similarity between CIFAR-10's category
  definitions at low resolution.
- **Ambiguous/atypical samples** (unusual poses, partial crops, camouflage)
  — a secondary cause, often producing low model confidence rather than
  confidently-wrong predictions, suggesting reasonable calibration on hard
  inputs.
- **Limited model capacity** — a contributing factor to the quadruped
  confusions specifically, since 32x32 resolution limits the fine detail
  available to separate visually similar four-legged animals.
- **Possible label noise** — a small number of high-confidence errors (e.g.
  #1, #3) may reflect imperfect or unusual ground-truth labels rather than
  model error, a known characteristic of CIFAR-10.

We did not observe clear evidence of **training instability** among these 20
samples (e.g., no signs of degenerate or nonsensical predictions); errors
were concentrated in visually justifiable class-confusion and ambiguous-case
patterns rather than appearing random.
