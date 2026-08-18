# Q1 — ResNeXt-29 Shrinking Sweep Results

| Model | Parameters | Final Accuracy |
|---|---:|---:|
| Baseline | 9.14M | 94.07% |
| 29_2x32d | 2.32M | 93.25% |
| 17_2x64d | 6.23M | 92.44% |
| 17_2x32d | 1.58M | 92.30% |
| 29_2x16d | 0.59M | 91.85% |
| 5_2x64d | 3.29M | 88.16% |

## Key Results

- **Baseline:** 9.14M parameters, 94.07% accuracy
- **Smallest model:** 29_2x16d — 0.59M parameters, 91.85% accuracy
- **Best reduced model:** 29_2x32d — 2.32M parameters, 93.25% accuracy
- **ResNeXt-17 (2×32D):** 1.58M parameters, 92.30% accuracy
- **17_2x64d:** 6.23M parameters, 92.44% accuracy
- **5_2x64d:** 3.29M parameters, 88.16% accuracy

## Selected Model

**ResNeXt-17 (2×32D)** reduces parameters from **9.14M to 1.58M** while retaining **92.30%** accuracy.
