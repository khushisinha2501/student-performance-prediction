# Student Performance Prediction using Neural Networks

A Keras regression model that predicts a student's final math grade (`G3`) from study habits and earlier grades.

> Built as part of a Deep Learning workshop.

## Dataset
UCI Student Performance dataset (`student-mat.csv`, 395 records). The notebook downloads it automatically.

## Approach
- **Features (5):** `studytime`, `failures`, `absences`, `G1`, `G2`
- **Target:** `G3` (final grade)
- **Split:** 60% train / 20% validation / 20% test (237 / 79 / 79 records)
- Standardized the features with `StandardScaler`.
- **Model:** 5 inputs, 8 hidden neurons (ReLU), 1 output. Loss: MSE. Trained for 200 epochs (batch size 32).
- Plotted training vs validation loss and predicted the grade for a new student.

## Results (test set)
| Metric | Value |
|---|---|
| MAE | 1.33 grade points |
| RMSE | 2.10 grade points |

## Tech stack
Python, Keras (TensorFlow), pandas, NumPy, Scikit-Learn, Matplotlib

## How to run
1. Install: `pip install tensorflow pandas scikit-learn matplotlib`
2. Open the notebook and choose **Run all** (internet is needed to download the dataset).
