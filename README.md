# Pneumonia Chest X-ray Classification

Deep learning project to classify chest x-ray images as Normal or Pneumonia.

## Dataset
Chest X-ray images in train, test and val folders (5,216 train, 624 test images). The train data is imbalanced (about 74% Pneumonia). The dataset is not included in this repo.

## Approach
- Resized images to 150x150 grayscale, 20% of train data used for validation
- Data augmentation and class weights to handle overfitting and imbalance
- Baseline CNN vs MobileNetV2 transfer learning

## Results (test data)
| Model | Accuracy | Pneumonia recall | ROC-AUC |
|---|---|---|---|
| Baseline CNN | 79.6% | 0.98 | 0.94 |
| MobileNetV2 | 83.7% | 0.98 | 0.95 |

The model rarely misses Pneumonia, but it still wrongly flags many Normal images (Normal recall 0.60).

## Tools
Python, TensorFlow/Keras, scikit-learn, pandas, matplotlib.
