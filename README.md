# Handwritten digit classification

How many neighbours should vote on a handwritten digit? This notebook compares four settings of scikit-learn’s K-nearest neighbours classifier on the built-in digits dataset.

## Run the notebook

Open [digit_classifier.ipynb](./digit_classifier.ipynb) in Jupyter or upload it to Google Colab and run the cells in order. The dataset comes with scikit-learn. No separate download is required.

## Experiment

Each of the 1,797 images is an 8 × 8 grid. The classifier uses the 64 pixel values to predict a digit from 0 to 9. The notebook uses 80% of the images for training and 20% for testing, with random seed 42.

| Neighbours | Test accuracy |
| ---: | ---: |
| 1 | 97.78% |
| 3 | 98.33% |
| 5 | **98.61%** |
| 9 | 98.06% |

Five neighbours gave the highest score on this split, just one more correct prediction than three neighbours across 360 test images.

## Evaluation caveat

All four settings were compared on the same test set. The highest score is exploratory. For a fresh evaluation, select the neighbour count by five-fold cross-validation on training data, then evaluate once on untouched examples.
