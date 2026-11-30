# Practical Lab 3 – Vanilla CNN and Fine-Tuned VGG16

## Dogs and Cats Image Classification

### Project Overview

This project compares two deep learning models for binary image classification:

- Custom Convolutional Neural Network (CNN)
- Fine-tuned VGG16 with pretrained ImageNet weights

The objective is to evaluate the effectiveness of transfer learning compared to training a CNN from scratch.

### Dataset

The Dogs vs Cats dataset was obtained from [Kaggle](https://www.kaggle.com/c/dogs-vs-cats/data).

Following the class notebook instructions, a subset of 5,000 images was selected from the original 25,000 images.

| Dataset | Cats | Dogs | Total |
|---|---:|---:|---:|
| Training | 1,000 | 1,000 | 2,000 |
| Validation | 500 | 500 | 1,000 |
| Testing | 1,000 | 1,000 | 2,000 |
| Total | 2,500 | 2,500 | 5,000 |

### Project Implementation

- Dataset preparation and verification
- Exploratory data analysis
- Image preprocessing and data augmentation
- Custom CNN architecture and training
- VGG16 transfer learning and fine-tuning
- Model checkpointing
- Training and validation performance analysis
- Model evaluation and comparison
- Failed prediction analysis
- Conclusions and future improvements

### Model Performance

Both models were evaluated using the same independent test dataset.

| Metric | Custom CNN | Fine-Tuned VGG16 |
|---|---:|---:|
| Accuracy | 79.40% | 97.25% |
| Precision | 77.27% | 97.39% |
| Recall | 83.30% | 97.10% |
| F1-score | 80.17% | 97.25% |
| Average Precision | 87.75% | 99.52% |
| Incorrect Predictions | 412 | 55 |

Precision, recall, F1-score and average precision use dogs as the positive class.

### Technologies Used

- Python
- TensorFlow and Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Pillow
- Jupyter Notebook

### How to Run

1. Clone this repository.
2. Create and activate a Python virtual environment.
3. Install the required dependencies using `python -m pip install -r requirements.txt`.
4. Download the Dogs vs Cats dataset from Kaggle.
5. Extract the original training images into `data/train/`.
6. Open `Practical_Lab3_CNN_VGG16.ipynb`.
7. Execute the notebook cells sequentially.

The dataset and trained model checkpoints are excluded from Git. Running the notebook generates the required dataset subsets, trained models and evaluation results.

### Conclusion

The fine-tuned VGG16 model outperformed the custom CNN across all evaluation metrics, improving test accuracy by 17.85 percentage points.

The results demonstrate the advantages of transfer learning when working with a relatively small training dataset.

### Course Information

**Institution:** Conestoga College

**Course:** CSCN8010 – Foundations of Machine Learning Frameworks

**Assignment:** Practical Laboratory 3