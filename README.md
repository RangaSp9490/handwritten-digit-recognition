# PRCP-1002: Handwritten Digit Recognition

## Project Overview
This project builds machine-learning models to recognize handwritten digits (0–9) from image data. Images are processed into numerical pixel features, and multiple classification algorithms are trained and compared.

## Objectives
- Explore and understand the handwritten-digit dataset.
- Preprocess image/pixel data for machine learning.
- Train and compare classification models.
- Tune selected hyperparameters using validation data.
- Evaluate the final model using appropriate metrics and visualizations.

## Models
The notebook may compare:
- Bernoulli Naive Bayes
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)

Record the actual model results and best hyperparameters after running the notebook.

## Project Workflow
1. Load and inspect the dataset.
2. Explore class distribution and sample images.
3. Preprocess the data and prepare train, validation and test splits.
4. Fit models on training data.
5. Tune hyperparameters using the validation set only.
6. Compare models using accuracy, precision, recall, F1-score and confusion matrix, as applicable.
7. Evaluate the selected model on the held-out test set.
8. Summarize findings.

## Requirements
- Python 3.9+ recommended
- Jupyter Notebook
- 8 GB RAM recommended; lower-memory systems may need reduced training samples or batch-based prediction.

## Installation
Run from the project folder:

```bash
python -m pip install -r requirements.txt
```

## Run the Notebook
```bash
jupyter notebook
```
Open the project notebook (`.ipynb`) and run cells in order.

## Memory Note
KNN and RBF-SVM can be memory-intensive on large pixel datasets. If your computer runs out of memory:
- Use a smaller subset for tuning.
- Predict in batches when possible.
- Reduce the number of tuning candidates.
- Avoid manually creating large pairwise distance arrays.
- Keep validation data separate from test data.

## Evaluation Results
Fill in these fields only after executing the notebook:
- Best model:
- Best validation score:
- Test accuracy:
- Precision / Recall / F1:
- Observations:

## Conclusion
This project demonstrates an end-to-end handwritten-digit classification workflow, from data exploration and preprocessing through model training, tuning and evaluation. The final conclusion should identify the best-performing model from the measured results and discuss limitations and possible improvements.

## Suggested Folder Structure
```text
PRCP_1002_Handwritten_Digit_Recognition/
├── notebook.ipynb
├── requirements.txt
└── README.md
```
