# Road Segmentation from Satellite Images Using Deep Learning

Deep Learning course group project using the DeepGlobe Road Extraction Dataset.

## Project Aim

Train a U-Net model to identify road pixels in satellite images and investigate
whether data augmentation improves segmentation performance.

## Dataset

DeepGlobe Road Extraction Dataset:
https://www.kaggle.com/datasets/balraj98/deepglobe-road-extraction-dataset

The full dataset is accessed through Kaggle and is not uploaded here.

## Team Responsibilities

- Member 1: Paired image-and-mask augmentation and visual verification.
- Member 2: Dataset inspection, preprocessing, and shared data splits.
- Member 3: Baseline U-Net training without augmentation.
- Member 4: U-Net training with augmentation.
- Member 5: Evaluation, comparisons, and error analysis.

## Notebook Order

1. 01_data_preparation.ipynb
2. 02_data_augmentation.ipynb
3. 03_baseline_U_net.ipynb
4. 04_augmented_unet.ipynb
5. 05_evaluation.ipynb

## Current Progress

- Data preparation and shared splits are complete (01).
- The augmentation demonstration is available. It includes paired flips and
  rotations, mask checks, and visual alignment examples (02).
- The baseline U-Net without augmentation is trained (03). The final version
  is Baseline V2; its results are in results/baseline_v2_complete_results.zip.
- The U-Net with augmentation is trained (04). It uses the same settings as
  Baseline V2. Its validation IoU was 0.584 vs 0.603 for Baseline V2 (20 epochs
  each); results are in results/augmented_unet_complete_results.zip.
- Both models are evaluated on the test set (05). Augmentation lowered test IoU
  from 0.601 to 0.583 at threshold 0.5. Details are in
  results/evaluation/evaluation_summary.md.

## Model Results

The trained model results for Baseline U-Net V2 and the Augmented U-Net are
stored in Google Drive:

https://drive.google.com/drive/folders/1OfMg0HMvjvhBxgZA2P3AE9uZBEpY_EnS?usp=sharing

See results/MODEL_RESULTS.md for a summary of both models and their test results.

## How to Run

1. Download the required notebook from this repository.
2. Open or upload it in Kaggle.
3. Attach the DeepGlobe Road Extraction Dataset.
4. Run the cells in order.

## Shared Experiment Rules

- Use the same final training, validation, and test splits.
- Split original images before generating patches.
- Apply augmentation only to training images and their matching masks.
- Keep validation and test data unchanged.
- Keep other training settings consistent for the augmentation comparison.
- Document dependencies, settings, and output locations.

## Repository Contents

- notebooks/: implementation notebooks.
- data/: dataset instructions and shared split lists.
- results/: training and evaluation results, and MODEL_RESULTS.md with the
  Google Drive link to the model results.
- report/: final research paper.
