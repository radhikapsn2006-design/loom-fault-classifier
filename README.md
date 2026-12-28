# Loom Fault Classifier from Vibration Data

## Project Overview
This project uses Machine Learning to identify different loom conditions based on vibration recordings.

The goal is to classify loom conditions into four categories:
- Normal
- Bearing Wear
- Belt Slip
- Misalignment

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Random Forest Classifier
- Google Colab

## Features Extracted
Three vibration features were used:
- RMS
- Peak
- Peak/RMS

## Model
A Random Forest Classifier was trained using an 80:20 train-test split.

## Model Performance
- Accuracy: 75%
- Training samples: 172
- Testing samples: 44

## Limitations
The dataset is synthetic and relatively small. The model requires further validation using real-world loom vibration data before it can be considered for factory use.

## Project Files
`loom_fault_classifier.ipynb` – Complete Python notebook containing data processing, feature extraction, model training and evaluation.

## Author
Radhika
