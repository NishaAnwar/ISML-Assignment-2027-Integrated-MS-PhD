# Task 1, Part 1 — Reproduction of VS Labels vs One-Hot Labels

## Setup
- **Architecture:** ResNeXt-29(2×64d), ~9.14M parameters
- **Dataset:** CIFAR-10
- **Training:** SGD, batch size 128, 60 epochs, LR schedule dropping at epochs 40 and 60
  (reduced from the paper's 200-epoch schedule due to compute/time constraints — the
  paper's own reproduction guidance permits reduced training iterations as long as
  the comparison remains fair and consistent across settings)
- **One-hot baseline:** `--v_classes 0 --alpha 0`
- **VS labels:** `--v_classes 10 --alpha 0.8` (paper's reported best setting for this architecture)

## Final Results (Epoch 60)

| Label type       | Test Accuracy |
|-------------------|---------------|
| One-hot (baseline) | 92.39% |
| VS labels (α=0.8, V=10) | **94.07%** |
| **Improvement** | **+1.68 points** |

## Comparison to Paper (Table 2, 200-epoch results)

| Label type | Paper (200 epochs) | Ours (60 epochs) |
|---|---|---|
| One-hot | 93.86% | 92.39% |
| VS labels | 95.27% | 94.07% |
| Improvement | +1.41 pts | +1.68 pts |

Our absolute accuracies are ~1.5 points lower than the paper's across both settings,
which is expected given the 3.3x shorter training schedule (60 vs 200 epochs) —
the model simply has less time to converge fully. However, the **relative
improvement from VS labels is preserved and even slightly larger** in our run,
confirming the paper's central claim reproduces under a reduced-compute setting.

## Training Curve

See `onehot_vs_vs_accuracy_curve.png`. Key observations:
- Both models follow near-identical trajectories in early epochs (high LR=0.1 phase),
  with VS labels tracking marginally above one-hot from around epoch 8 onward.
- Both show the characteristic sharp jump in test accuracy at epoch 40 when the
  learning rate drops from 0.1 to 0.01 — one-hot jumps from ~87% to ~91%, VS labels
  from ~90% to ~93.5%.
- After the epoch-40 LR drop, VS labels maintain a consistent ~1.5-2 point lead over
  one-hot through to epoch 60, matching the paper's qualitative finding that VS
  labels provide a persistent accuracy advantage, not just a transient one.
- One-hot's curve is visibly noisier/more volatile during the high-LR phase
  (epochs 1-39) than VS's curve — a first hint of the paper's calibration/
  regularization claims, worth noting even though formal calibration metrics
  (ECE) are outside this task's scope.

## Files in this folder
- `onehot_full_log.txt` — complete raw training log, one-hot baseline
- `vs_full_log.txt` — complete raw training log, VS labels
- `onehot_curve.csv` — per-epoch train/test accuracy, one-hot
- `vs_curve.csv` — per-epoch train/test accuracy, VS labels
- `onehot_vs_vs_accuracy_curve.png` — comparison plot
- `RESULTS_SUMMARY.md` — this file
