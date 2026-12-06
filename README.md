# Breast Cancer Tumor Detection Using MobileNetV2

## Project Overview

This project implements a deep learning based image classification system for detecting tumor tissue from histopathology image patches.

The project uses the PatchCamelyon (PCam) dataset and classifies each image into two categories:

- **Normal**
- **Tumor**

The model uses **MobileNetV2 transfer learning** with ImageNet pretrained weights, followed by fine-tuning for the histopathology classification task.

## Dataset

The PatchCamelyon dataset was loaded using Hugging Face Datasets.

For this experiment, the following subsets were used:

- Training: 20,000 images
- Validation: 4,000 images
- Testing: 4,000 images

Each image is a 96 × 96 RGB histopathology image patch.

## Model Architecture

The model consists of:

```text
Input Image (96 × 96 × 3)
          ↓
Data Augmentation
          ↓
MobileNetV2
(ImageNet pretrained)
          ↓
Global Average Pooling
          ↓
Dropout (0.3)
          ↓
Dense Layer (1 neuron)
          ↓
Sigmoid Activation
          ↓
Normal / Tumor
```

## Data Augmentation

The following augmentation techniques were used:

- Random horizontal and vertical flipping
- Random rotation
- Random zoom

Data augmentation helps the model generalize better and reduce overfitting.

## Training Approach

The model was trained in two stages.

### 1. Transfer Learning

Initially, the MobileNetV2 base model was frozen and only the newly added classification layers were trained.

### 2. Fine-Tuning

After the initial training phase, the MobileNetV2 layers were unfrozen and fine-tuned using a smaller learning rate.

This allows the pretrained visual features to adapt to histopathology images.

## Training Techniques

The project uses:

- Adam optimizer
- Binary cross-entropy loss
- Early stopping
- Model checkpointing
- Learning-rate reduction
- Dropout
- Data augmentation

## Evaluation

The model was evaluated using:

- Accuracy
- Precision
- Recall
- Confusion Matrix
- Classification Report
- ROC-AUC
- ROC Curve

These metrics provide a more complete evaluation than accuracy alone.

## Technologies Used

- Python
- TensorFlow
- Keras
- MobileNetV2
- Hugging Face Datasets
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Notebook

The complete implementation is available in:

`patchcamelyon_cancer_detection.ipynb`

## Future Improvements

Possible improvements include:

- Training using the complete dataset
- Comparing MobileNetV2 with other CNN architectures
- Hyperparameter optimization
- Optimizing the classification threshold
- Adding model explainability using techniques such as Grad-CAM
- External validation using an independent dataset
- Deploying the trained model as a web application

## Disclaimer

This project is an academic/research prototype for image classification and is not intended to provide clinical diagnosis or replace professional medical evaluation.
