# Model Results

The trained model results are stored in Google Drive because the files are too
large for this repository:

**[Model results folder (Google Drive)](https://drive.google.com/drive/folders/1OfMg0HMvjvhBxgZA2P3AE9uZBEpY_EnS?usp=sharing)**

The folder contains the results for both models:

| Model | Augmentation | Training notebook |
|---|---|---|
| Baseline U-Net V2 | No | `notebooks/03_baseline_U_net.ipynb` |
| Augmented U-Net | Yes (horizontal/vertical flips and 90° rotations) | `notebooks/04_augmented_unet.ipynb` |

Both models use the same data splits, preprocessing, architecture, loss,
and training settings. The only difference is augmentation of the training set.

## Test Results

Evaluated on the same 934 test images (512 × 512) in `notebooks/05_evaluation.ipynb`.

| Model | Threshold | IoU | Dice | Precision | Recall | Accuracy |
|---|---:|---:|---:|---:|---:|---:|
| Baseline U-Net V2 | 0.5 | 0.6014 | 0.7511 | 0.7683 | 0.7346 | 0.9787 |
| Augmented U-Net | 0.5 | 0.5833 | 0.7368 | 0.7613 | 0.7138 | 0.9777 |
| Baseline U-Net V2 | 0.3 (tuned) | 0.6026 | 0.7520 | 0.7455 | 0.7586 | 0.9781 |
| Augmented U-Net | 0.3 (tuned) | 0.5858 | 0.7388 | 0.7363 | 0.7413 | 0.9771 |

Augmentation lowered test IoU by 1.81 percentage points at threshold 0.5 and
by 1.68 points at the tuned threshold.

## Files in This Repository

- `baseline_v2_complete_results.zip`: Baseline V2 training curves, history, threshold tuning, and summary.
- [Baseline_V2_Test_Results.zip](Baseline_V2_Test_Results.zip) contains Baseline V2 test metrics, a confusion matrix, segmentation examples, and error analysis.
- `augmented_unet_complete_results.zip`: Augmented U-Net training curves, history, threshold tuning, and comparison with the baseline.
- `evaluation/`: test-set evaluation, including metrics, confusion matrices, per-image IoU, and error analysis. See `evaluation/evaluation_summary.md`.
- `evaluation_results.zip`: a zipped copy of `evaluation/`.
