# ISML Assignment - 2027

Reproduction and extension of **"Virtual Smoothing Labels"** on CIFAR-10 with
ResNeXt-29(2×64d). This repository contains all code, logs, results, and
analysis for the five-part assignment based on the VS labels paper.

## Overview

| Question | Description | Folder |
|---|---|---|
| **Q1 — Reproduction** | Reproduce paper's core result: one-hot vs. VS labels | [ISML Assignment - 2027 Q1/Q1 (Reproduction Task)](./ISML%20Assignment%20-%202027%20Q1/Q1%20%28Reproduction%20Task%29/) |
| **Q1 — Shrinking** | Shrink ResNeXt-29 (width/depth) — smallest model without major accuracy loss | [ISML Assignment - 2027 Q1/Q1 (Shrinking Task)](./ISML%20Assignment%20-%202027%20Q1/Q1%20%28Shrinking%20Task%29/) |
| **Q2** | Original ablation: does VS improve representations, or is it generic regularization? | [ISML Assignment - 2027 Q2/](./ISML%20Assignment%20-%202027%20Q1/Q2) |
| **Q3** | Ablation on number of virtual classes (V = 5, 10, 20) | [ISML Assignment - 2027 Q3/](./ISML%20Assignment%20-%202027%20Q1/Q3) |
| **Q4** | Deliberately break the test-time rule (include virtual classes in prediction) | [ISML Assignment - 2027 Q4/](./ISML%20Assignment%20-%202027%20Q1/Q4) |
| **Q5** | Error analysis on 20 misclassified test samples | [ISML Assignment - 2027 Q5/](./ISML%20Assignment%20-%202027%20Q1/Q5) |

Each question folder is self-contained with its own logs, plots, notebook(s),
and a results summary file (`RESULTS_SUMMARY.md` or `RESULTS.md` — see each
folder for the exact name) documenting findings and discussion.

## Repository Structure

```
.
├── README.md                                  <- you are here
├── Q1/
│   ├── Q1 (Reproduction Task)/
│   │   ├── logs/
│   │   │   ├── onehot_full_log.txt
│   │   │   └── vs_full_log.txt
│   │   ├── plots/
│   │   │   └── onehot_vs_vs_accuracy_curve.png
│   │   ├── one_hot_label.ipynb
│   │   ├── VS_label.ipynb
│   │   └── RESULTS_SUMMARY.md
│   └── Q1 (Shrinking Task)/
│       ├── logs for each variant/
│       ├── plots/
│       ├── Q1_part2.ipynb
│       ├── Q1_part2_ResNeXt17_2x32D_RemainingEpochs.ipynb   <- resume run for one variant
│       └── Results.md
├── Q2/
│   ├── plots/
│   │   └── q2_linear_probe_combined.png
│   ├── task2_linear_probe.ipynb
│   └── RESULTS.md
├── Q3/
│   ├── logs/
│   │   ├── q3_v5_log.txt
│   │   ├── q3_v10_log.txt
│   │   └── q3_v20_log.txt
│   ├── plots/
│   │   └── q3_v_ablation_publication.png
│   ├── train_v5.ipynb
│   ├── train_v10.ipynb
│   ├── train_v20.ipynb
│   ├── analysis.ipynb
│   ├── README.md
│   └── RESULTS.md
├── Q4/
│   ├── plots/
│   │   └── q4_virtual_class_test_time.png
│   ├── task4_virtual_class_test_time.ipynb
│   └── RESULTS.md
└── Q5/
    ├── plots/
    │   └── q5_misclassified_samples.png
    ├── task5_error_analysis.ipynb
    └── RESULTS.md
```

## Common Setup (applies to every task)

All experiments use the authors' public repository
(`zhiyang3344/virtual-smoothing`) as a base, with the following fixes applied
before any training run — these are genuine bugs in the original public
code, not modifications of our own:

1. **Hardcoded dataset path** — redirected to the correct path for
   Colab/Kaggle environments.
2. **Missing `--sub_alpha` CLI argument** — referenced in the training loop
   but never defined in the argument parser; added with a disabling default.
3. **Mismatched `.format()` call** — the epoch-end logging statement was
   missing one required argument, causing a crash at the end of every epoch.
4. **DataLoader worker deadlock** — reduced `num_workers` to avoid hangs in
   constrained container environments (Kaggle in particular).

All five tasks share:
- **Architecture:** ResNeXt-29(2×64d) and shrunk variants (Task 1b)
- **Dataset:** CIFAR-10 (raw `[0,1]` pixel scaling — no mean/std
  normalization, matching the authors' actual training pipeline)
- **Framework:** PyTorch

## Compute Notes

Due to free-tier GPU quota limits (Google Colab daily limits, Kaggle's 30
GPU-hr/week cap), several experiments used a **reduced epoch schedule**
relative to the paper's 200-epoch setup (typically 30–60 epochs, noted
per-task in each `RESULTS.md`). Where results diverge from the paper's
reported numbers, this is called out explicitly and is generally attributed
to the shortened schedule rather than a methodological error.

## Model Checkpoints

`.pt` checkpoint files are **not included in this repository** due to
GitHub's file-size limits.

## How to Navigate

Most question folders contain a single results file (`RESULTS.md` or
`RESULTS_SUMMARY.md`) that covers both setup and findings together — this is
the file to start with in each folder. Q3 is the exception, with setup/
reproduction steps split into a separate `README.md` and findings in
`RESULTS.md`. Plots referenced in each results file are in that folder's
`plots/` subfolder. Training logs (raw, unedited) are provided alongside for
verification.
