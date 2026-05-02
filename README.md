# Gen Z Burnout Risk Classification with Neural Networks

## Overview

This project studies multiclass classification of burnout risk in Gen Z using a tabular dataset with lifestyle, digital behavior and mental wellness variables. The workflow compares a linear softmax baseline, shallow neural networks, hyperparameter search and deeper fully connected neural network architectures.

## Dataset/Source

The project uses the Gen Z Mental Wellness & Digital Lifestyle Patterns dataset from Kaggle:

https://www.kaggle.com/datasets/hammadansari7/gen-z-mental-wellness-and-digital-lifestyle-patterns

The dataset contains 10,000 observations and 22 variables. The target variable is `Burnout_Risk`, with Low, Medium and High classes. The raw Excel file is not included in this standalone repository.

## Methodology

- Stratified train-validation-test split.
- z-score normalization for numerical predictors.
- One-hot encoding for categorical predictors.
- Class weighting to address class imbalance.
- Linear softmax baseline.
- Shallow neural network.
- Keras Tuner Hyperband search.
- Deep MLP with dropout regularization.
- Activation function and optimizer comparison.

## Main Outputs

- Notebook-based modeling workflow in `notebooks/`.
- Final coursework report in `report/`.
- Accuracy, precision, recall, F1-score, confusion matrix and training curve evaluation.

## Tools

Python, TensorFlow, Keras, Keras Tuner, scikit-learn, pandas, NumPy, Matplotlib and Seaborn.

## Repository Structure

```text
.
|-- data/
|   `-- README.md
|-- notebooks/
|   `-- genz_burnout_neural_network_classification.ipynb
|-- report/
|   `-- genz_burnout_neural_network_classification.pdf
|-- results/
|   `-- figures/
|-- .gitignore
|-- README.md
`-- requirements.txt
```

## Data Availability Note

The raw Excel dataset is intentionally excluded. Download the data from Kaggle and place it locally in `data/` if you want to reproduce the notebook.

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/genz_burnout_neural_network_classification.ipynb
```

