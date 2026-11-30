# Practical Lab 3 – Vanilla CNN and Fine-Tuned VGG16

## Dogs and Cats Image Classification

### Project Overview

This project compares two deep learning models for binary image classification:

- Custom Convolutional Neural Network (CNN)
- Fine-tuned VGG16 with pretrained ImageNet weights

The objective is to evaluate the effectiveness of transfer learning compared to training a CNN from scratch.

### Dataset

The Dogs vs Cats dataset was obtained from [Kaggle](https://www.kaggle.com/c/dogs-vs-cats/data).

Only the original labelled training dataset (`train.zip`), containing 25,000 images (12,500 cats and 12,500 dogs), was used. The original Kaggle test dataset (`test1.zip`) was not used.

Following the class notebook instructions, a subset of 5,000 images was selected using the following image indices for each class:

- Training: 0–999
- Validation: 1000–1499
- Testing: 1500–2499

The training, validation and testing subsets are separate and balanced.

| Dataset | Cats | Dogs | Total |
|---|---:|---:|---:|
| Training | 1,000 | 1,000 | 2,000 |
| Validation | 500 | 500 | 1,000 |
| Testing | 1,000 | 1,000 | 2,000 |
| **Total** | **2,500** | **2,500** | **5,000** |

#### Dataset Setup for Reproducibility

1. Download `train.zip` from the Kaggle dataset page.
2. Extract the images into the `data/train/` directory inside the project.
3. Ensure the images retain their original filenames, such as `cat.0.jpg` and `dog.0.jpg`.
4. Run the dataset preparation section of the notebook to automatically generate the required training, validation and testing subsets.

The dataset is excluded from the GitHub repository due to its size.

### Project Implementation

- Dataset preparation and verification
- Exploratory data analysis
- Image preprocessing and data augmentation
- Custom CNN architecture and training
- VGG16 transfer learning and fine-tuning
- Model checkpointing
- Training and validation performance analysis
- Model evaluation and comparison
- Precision-recall curve analysis
- Failed prediction analysis
- Conclusions, limitations and future improvements

### Model Performance

Both models were evaluated using the same independent test dataset containing 2,000 images.

| Metric | Custom CNN | Fine-Tuned VGG16 |
|---|---:|---:|
| Accuracy | 79.40% | 97.25% |
| Precision | 77.27% | 97.39% |
| Recall | 83.30% | 97.10% |
| F1-score | 80.17% | 97.25% |
| Average Precision | 87.75% | 99.52% |
| Correct Predictions | 1,588 | 1,945 |
| Incorrect Predictions | 412 | 55 |

Precision, recall, F1-score and average precision use dogs as the positive class. Separate classification reports are provided in the notebook for both cats and dogs.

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
4. Download the original labelled training dataset (`train.zip`) from Kaggle.
5. Extract the original training images into `data/train/` as described in the Dataset Setup section.
6. Open `Practical_Lab3_CNN_VGG16.ipynb`.
7. Select the Python kernel associated with the virtual environment.
8. Execute the notebook cells sequentially.

The dataset and trained model checkpoints are excluded from Git. Running the notebook generates the required dataset subsets, trained models and evaluation results.

### Execution Environment

The notebook was implemented and tested using the following environment:

- Python 3.13
- TensorFlow 2.21.0
- Windows operating system
- CPU-based model training

Training VGG16 may take considerable time depending on the available hardware. An internet connection is required for the initial download of the pretrained ImageNet weights.

The notebook includes saved outputs, graphs, training histories and evaluation results, allowing the results to be reviewed without retraining the models.

### Conclusion

The fine-tuned VGG16 model outperformed the custom CNN across all five evaluation metrics, improving test accuracy from 79.40% to 97.25%, an increase of 17.85 percentage points.

The number of incorrect predictions decreased from 412 to 55, representing an approximately 86.65% reduction in classification errors.

Although VGG16 requires more computational resources than the custom CNN, it achieved considerably better classification performance on the selected dataset.

The results demonstrate the advantages of transfer learning when working with a relatively small training dataset.

### Course Information

**Institution:** Conestoga College

**Course:** CSCN8010 – Foundations of Machine Learning Frameworks

**Assignment:** Practical Laboratory 3 – Vanilla CNN and Fine-Tuned VGG16 for Dogs and Cats Classification