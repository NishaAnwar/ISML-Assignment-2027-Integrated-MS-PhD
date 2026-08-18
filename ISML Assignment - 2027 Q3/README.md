# Task 3: Ablation on Number of Virtual Classes (V)

## Purpose

This task investigates how the number of virtual smoothing classes (V) affects
model accuracy under Virtual Smoothing (VS) labels, extending the paper's own
V-ablation (Table 12) to our reproduction setup. We fix the smoothing strength
(alpha=0.8) and vary V across three settings: V=5, V=10 (= number of real
classes K, the paper's reported near-optimal setting), and V=20.

## Setup

* **Architecture:** ResNeXt-29(2x64d), \~9.14M parameters
* **Dataset:** CIFAR-10
* **Training:** SGD, batch size 128, 30 epochs, learning rate dropped at epoch 20
* **Fixed:** alpha = 0.8 across all three runs (only V varies)
* **Varied:** V in {5, 10, 20}

## Files

|File|Description|
|-|-|
|`train\_v5.ipynb`|Trains the V=5 configuration|
|`train\_v10.ipynb`|Trains the V=10 configuration|
|`train\_v20.ipynb`|Trains the V=20 configuration|
|`analysis.ipynb`|Parses all three training logs and generates the comparison plots|
|`logs/q3\_v5\_log.txt`|Full training log, V=5|
|`logs/q3\_v10\_log.txt`|Full training log, V=10|
|`logs/q3\_v20\_log.txt`|Full training log, V=20|
|`plots/q3\_v\_ablation\_publication.png`|Final accuracy vs. V, and training curves by V|
|`RESULTS.md`|Final numbers and written discussion|





## Results Summary

|V|Final Test Accuracy|
|-|-|
|5|86.70%|
|10|91.52%|
|20|92.88%|

Full discussion of these results, including comparison to the paper's own
V-ablation finding, is in `RESULTS.md`.

