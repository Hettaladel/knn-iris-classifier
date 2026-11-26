# KNN Iris Classifier

**Date:** December 2024 · 3rd-year engineering (ING 3), module FIA (Fundamentals of Artificial Intelligence), University of Boumerdès (UMBB)
**Team:** Adel Hettal, Abderrahmane Ferhat
**Project summary (PDF):** [docs/project-summary.pdf](docs/project-summary.pdf)

Classifies the three Iris flower species with a k-nearest-neighbours model (k = 3).

## What it does
1. Loads the Iris dataset from scikit-learn.
2. Plots sepal length vs. sepal width, coloured by species.
3. Splits the data 80/20 into training and test sets.
4. Trains a `KNeighborsClassifier` and reports test accuracy.

## Run it
Python 3.10+:
```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python knn_iris.py
```
A plot window opens first; close it to see the accuracy. Tested on 25 Nov 2026 with Python 3.12, scikit-learn 1.9, NumPy 2.5, Matplotlib 3.11.

Output on the fixed split (`random_state=42`): `Accuracy: 1.0`

## Stack
Python · NumPy · scikit-learn · Matplotlib

## Note
The Iris dataset is small and easy to separate, so a perfect score on one 30-sample test split says little about the model. This was a first hands-on exercise with scikit-learn, not a benchmark.
