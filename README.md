# Week 1: Handwritten Digit Classifier (scikit-learn)

## Dataset
`load_digits` (scikit-learn). 1,797 images of handwritten digits (0-9), each 8x8 pixels, flattened to 64 features.

## Model
K-Nearest Neighbours (`KNeighborsClassifier`). Split: 80% train / 20% test, `random_state=42`. The model is trained only on the training split.

## Results

| n_neighbors (k) | Test accuracy |
|---|---|
| 1 | 0.9778 |
| 3 | 0.9833 |
| 5 | 0.9861 |
| 9 | 0.9806 |

**Best test accuracy:** 98.61% (k = 5)

## How to run
Open `digit_classifier.ipynb` in Google Colab (or Jupyter) and run all cells. No extra data download is needed.

