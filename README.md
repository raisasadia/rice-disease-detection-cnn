# rice-disease-detection-cnn
# Rice Disease Detection with Transfer Learning (CNN Comparison)

Code for the paper:
Khan, M. A. R., **Raisa, U. S.**, et al. (2026). *Transfer learning-based
comparative study of CNN architectures for automated rice disease detection
in Bangladesh.* Franklin Open, 15, 100513.
[Paper link](https://www.sciencedirect.com/science/article/pii/S2773186326000290)

## Overview
Compares pre-trained CNNs (transfer learning, TensorFlow/Keras) for
classifying three rice leaf diseases: bacterial blight, blast and tungro.

## Dataset
4,330 images.

## Results
| Model | Optimizer | Accuracy |
|---|---|---|
| VGG16 | RMSProp | 98.44% |
| ResNet50 | RMSProp | 49.5% |
| InceptionResNetV2 | RMSProp | 98.2% |

**Note:** As reported in the paper, ResNet50 performed poorly due to overfitting and feature-learning limitations on this dataset.

![Confusion matrix](Result%20images/rice_vgg/rice_vgg.png)

## How to run
Open any notebook in `notebooks/` with Google Colab, set the dataset path, and run all cells.
Set DATA_DIR at the top of each notebook to your dataset folder.

## Tools
TensorFlow, Keras (ImageDataGenerator, VGG16 / ResNet50 / InceptionResNetV2),
NumPy, Matplotlib
