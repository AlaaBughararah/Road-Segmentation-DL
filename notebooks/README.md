# Project Notebooks

Upload each member's notebook here using the agreed filenames.

Run the notebooks in the order explained in the main project README.

| Notebook | Member | Description |
|---|---|---|
| 01_data_preparation.ipynb | Member 2 | Dataset inspection, preprocessing, shared splits |
| 02_data_augmentation.ipynb | Member 1 | Paired image-and-mask flips and rotations |
| 03_baseline_U_net.ipynb | Member 3 | Final baseline U-Net (V2) without augmentation |
| 03_baseline_unet_v1_experiment.ipynb | Member 3 | Earlier baseline version, kept for reference |
| 04_augmented_unet.ipynb | Member 4 | Same U-Net as Baseline V2, trained with augmentation |
| 05_evaluation.ipynb | Member 5 | Test-set evaluation and comparison of both models |

The augmentation notebook demonstrates reusable transformations;
Member 4 integrates them into the training pipeline.
