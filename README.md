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
## Results

The final fine-tuned model was evaluated on 4,000 test images.

| Metric | Score |
|---|---:|
| Test Accuracy | 75.67% |
| Precision | 87.49% |
| Recall | 59.69% |
| Tumor F1-Score | 71% |
| ROC-AUC | 0.8688 |
| Test Loss | 0.6288 |

### Classification Report

| Class | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| Normal | 0.70 | 0.92 | 0.79 |
| Tumor | 0.87 | 0.60 | 0.71 |

### Confusion Matrix

```text
                 Predicted
               Normal  Tumor
Actual Normal   1838    170
       Tumor     803   1189
```

The model achieved a test accuracy of 75.67% and a ROC-AUC of 0.8688. The tumor precision was 87.49%, while tumor recall was 59.69%.

The relatively high precision indicates that most images predicted as tumor were actually tumor cases. However, the lower recall indicates that the model missed some actual tumor cases.

### Transfer Learning vs Fine-Tuning

Before fine-tuning:

- Test Accuracy: 80.37%
- ROC-AUC: 0.8848

After fine-tuning:

- Test Accuracy: 75.67%
- ROC-AUC: 0.8688

In this experiment, fine-tuning decreased the test performance. Further experiments with the number of unfrozen layers, learning rate, and fine-tuning strategy could potentially improve the model.
