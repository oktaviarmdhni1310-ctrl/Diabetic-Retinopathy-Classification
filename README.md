# Diabetic Retinopathy Classification from Fundus Images Using CNN

## Overview
This project focuses on classifying diabetic retinopathy severity from retinal fundus images using a deep learning approach.

The model classifies images into five severity grades, ranging from Grade 0 (No DR) to Grade 4 (Proliferative DR).

## Dataset
- Dataset: Indian Diabetic Retinopathy Image Dataset (IDRiD)
- Total images used: 455
- Number of classes: 5

## Methodology
- EfficientNet-B3
- Transfer Learning with pretrained ImageNet weights
- CLAHE image preprocessing
- Image augmentation
- Stratified train-validation-test split
- WeightedRandomSampler and class weighting
- Grad-CAM for model interpretability

## Tools and Technologies
- Python
- Google Colab
- PyTorch
- OpenCV
- Albumentations
- timm
- Scikit-learn

## Model Evaluation
Test set results:
- AUC-ROC Macro: 0.8186
- Accuracy: 55.07%
- Cohen's Kappa: 0.6747

## Project Structure
- `diabetic_retinopathy_classification.ipynb`: Main research notebook.

## Publication
This research was presented at the Universitas Ma Chung National Seminar 2026.

**Paper:** Klasifikasi Retinopati Diabetik dari Citra Fundus Menggunakan CNN.

[Read the published paper](https://ocs.machung.ac.id/index.php/seminarnasionalmachung/article/view/944)
