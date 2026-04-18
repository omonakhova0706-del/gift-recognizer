# ML Image Classification with PCA

This project focuses on building and optimizing machine learning models for image classification using dimensionality reduction techniques.

## Overview
The goal was to develop a robust classification pipeline and analyze how dimensionality reduction impacts model performance and efficiency.

## What I did
- Built classification models using:
  - Support Vector Machine (SVM)
  - K-Nearest Neighbors (KNN)
- Applied PCA for dimensionality reduction
- Performed hyperparameter tuning using GridSearchCV
- Handled class imbalance using SMOTE
- Evaluated models using weighted F1-score and confusion matrices

## Dataset
- Image dataset represented as flattened grayscale images (20x20 pixels)
- Multi-class classification problem

## Results
- Best model: KNN with optimized hyperparameters
- Achieved ~0.73 weighted F1-score
- Demonstrated improved efficiency with reduced dimensionality

## Tech Stack
- Python
- scikit-learn
- NumPy
- Matplotlib

## Key Takeaways
- Learned how to build complete ML pipelines
- Gained experience with model selection, evaluation, and optimization
- Understood the impact of dimensionality reduction on performance
