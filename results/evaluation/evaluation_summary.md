# DeepGlobe road segmentation evaluation

## Methods

Both saved U-Nets were evaluated on the same 934 unaugmented labeled DeepGlobe holdout images at 512 × 512 pixels. A prediction was road when its probability was ≥ the threshold. Global metrics came from confusion counts summed across images. Both models used 0.5 for the fixed comparison. The optimized comparison selected each threshold independently on the 934-image validation split using global road IoU and a grid from 0.1 to 0.9.

## Test results and research conclusion

### Fixed threshold

| Model | Threshold | IoU | Dice | Precision | Recall | Accuracy |
|---|---:|---:|---:|---:|---:|---:|
| Baseline U-Net V2 | 0.5 | 0.6014 | 0.7511 | 0.7683 | 0.7346 | 0.9787 |
| Augmented U-Net | 0.5 | 0.5833 | 0.7368 | 0.7613 | 0.7138 | 0.9777 |
| Augmented minus baseline (pp) | — | -1.81 | -1.43 | -0.69 | -2.08 | -0.10 |

The augmented run had lower test IoU. The difference was -1.81 percentage points (95% paired image-bootstrap interval [-2.15, -1.49] pp, 5,000 replicates).

False positives were 2,374,126 for Baseline V2 and 2,397,487 for the augmented model (+23,361 pixels). False negatives were 2,843,497 and 3,066,668, respectively (+223,171 pixels). Precision changed by -0.69 pp and recall by -2.08 pp. The augmented model scored lower on both precision and recall.

Per-image IoU improved on 318 images, declined on 614, and tied on 2.

### Validation-optimized thresholds

| Model | Threshold | IoU | Dice | Precision | Recall | Accuracy |
|---|---:|---:|---:|---:|---:|---:|
| Baseline U-Net V2 | 0.3 | 0.6026 | 0.7520 | 0.7455 | 0.7586 | 0.9781 |
| Augmented U-Net | 0.3 | 0.5858 | 0.7388 | 0.7363 | 0.7413 | 0.9771 |
| Augmented minus baseline (pp) | — | -1.68 | -1.32 | -0.92 | -1.73 | -0.10 |

The augmented run had lower test IoU. The difference was -1.68 percentage points (95% paired image-bootstrap interval [-2.00, -1.37] pp, 5,000 replicates).

False positives were 2,774,472 for Baseline V2 and 2,845,151 for the augmented model (+70,679 pixels). False negatives were 2,586,586 and 2,771,615, respectively (+185,029 pixels). Precision changed by -0.92 pp and recall by -1.73 pp. The augmented model scored lower on both precision and recall.

Per-image IoU improved on 333 images, declined on 601, and tied on 0.

The augmented checkpoint reduced global road IoU under both protocols.

## Qualitative observations

- Random, ID 275642. IoU 0.631 → 0.592. Augmented minus baseline error counts were +531 FP and +54 FN.
- Random, ID 185245. IoU 0.780 → 0.731. Augmented minus baseline error counts were +142 FP and +36 FN.
- Augmentation gain, ID 824589. IoU 0.099 → 0.312. Augmented minus baseline error counts were +31 FP and -294 FN.
- Augmentation gain, ID 431034. IoU 0.657 → 0.853. Augmented minus baseline error counts were -857 FP and +86 FN.
- Augmentation loss, ID 93880. IoU 0.313 → 0.000. Augmented minus baseline error counts were -257 FP and +231 FN.
- Augmentation loss, ID 253941. IoU 0.302 → 0.001. Augmented minus baseline error counts were -4 FP and +1,256 FN.
- Challenging, ID 519597. IoU 0.000 → 0.000. Augmented minus baseline error counts were +57 FP and -2 FN.
- Challenging, ID 484186. IoU 0.000 → 0.002. Augmented minus baseline error counts were -186 FP and -1 FN.

### Reviewed image features

- ID 824589, thin roads. The augmented model recovered more of the thin diagonal road crossing the fields, reducing false-negative pixels from 1,171 to 877. The long blue sections in both maps show that portions of the route still disappear.
- ID 431034, visually similar background. The baseline marked several straight segments across the middle of the fields where the reference mask shows background. The augmented prediction mostly removed those segments. False positives fell from 1,131 to 274 while false negatives increased from 0 to 86.
- ID 253941, disconnected segments. The labeled road runs along the forest at the lower image edge. The baseline recovered a portion of the route with visible gaps, while the augmented error map shows nearly the entire route in blue. False negatives increased from 2,909 to 4,165.
- ID 519597, intersections. Both error maps show blue along the main annotated road and its connecting branches on the left and near the center. Both models instead predicted part of the diagonal feature near the lower-right edge, where the reference mask labels background.

## Limitations

- Road occupied 4.38% of test pixels. Pixel accuracy is strongly influenced by the background class.
- Resizing to 512 × 512 can remove fine details. Pixel overlap metrics do not measure whether predicted roads form usable connected routes.
- This internal holdout estimates performance on the shared DeepGlobe split. Geographic transfer would require a holdout defined by region or an external dataset.
- Each condition represents a single trained checkpoint. The paired interval reflects resampling of holdout images conditional on these runs and thresholds. It does not capture training-seed variability or potential geographic dependence between tiles.

## Baseline verification

Baseline validation selected 0.3. IoU at 0.3 was 0.604681 (approved 0.604681, selected 0.3). The validation result matches the approved reference under the stated checks. The baseline test result is outside the 5e-06 tolerance. There were 0 test pixels exactly on the threshold. Both confusion matrices contain 244,842,496 test pixels, including 10,715,204 labeled road pixels. The new run predicted +57,786 road pixels relative to the approved run. Applying the same metric formulas to the approved confusion matrix reproduces the historical scores within tolerance. Unresolved differences: iou, dice, precision, recall, accuracy. Split-list membership, Member 2 preprocessing, and complete global count aggregation passed in this run. The approved notebook records a Windows CPU evaluation and gives no test prediction files or checkpoint checksum. The exact source of the difference in predictions remains unresolved.

- iou: approved 0.602269, recomputed 0.602581, strict diagnostic 0.602581.
- dice: approved 0.751770, recomputed 0.752013, strict diagnostic 0.752013.
- precision: approved 0.747261, recomputed 0.745533, strict diagnostic 0.745533.
- recall: approved 0.756334, recomputed 0.758606, strict diagnostic 0.758606.
- accuracy: approved 0.978141, recomputed 0.978104, strict diagnostic 0.978104.

## Reproducibility

- Batch size 4, seed 42, 5,000 bootstrap replicates.
- Manifest SHA-256 `199a1c403a50bcfedfe1c0c4d3e98b716ca140d4e9e4a68435e0b9e4543d1bf8`.
- Member 2 notebook SHA-256 `b31ffe377a8de3dc1aa973cd28b78fbc99c1ef6c475f915cd9fa681d46f6a276`.
- Baseline U-Net V2 checkpoint `baseline_unet_v2.keras`, SHA-256 `40cebac36c3629cef7dd31868f8e6204f1336033b517c9fd2dd9c8f194112311`.
- Augmented U-Net checkpoint `augmented_unet.keras`, SHA-256 `48e38a1b7331d37fb07d7129a34f000c134f4bd93ee1e260304d042a3711ec85`.
- Library versions: TensorFlow 2.22.0, Keras 3.15.1, NumPy 2.5.4, Pandas 3.0.6, Pillow 13.0.0, Matplotlib 3.10.7.
