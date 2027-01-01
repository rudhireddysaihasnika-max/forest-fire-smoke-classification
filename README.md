# forest-fire-smoke-classification
Deep Learning-Based Forest Fire and Smoke Image Classification using Transfer Learning.
# Deep Learning-Based Forest Fire and Smoke Classification

## Project Overview

Forest fires are a serious environmental problem that can cause damage to forests, wildlife, and human lives. Early identification of fire and smoke can help support faster monitoring and response.

This project uses Deep Learning and Transfer Learning techniques to classify forest images into different categories related to smoke and fire.

## Objectives

- To develop a deep learning-based forest fire and smoke classification system.
- To compare the performance of different pre-trained CNN architectures.
- To identify the model that provides the best classification accuracy.

## Deep Learning Models

The following five architectures were implemented and evaluated:

1. Xception
2. ResNet50V2
3. InceptionV3
4. NASNetMobile
5. ConvNeXtLarge

## Dataset

The project uses forest images for classification.

The dataset includes the following categories:

- Smoke
- Smoke-Fire

## Technologies Used

- Python
- Google Colab
- TensorFlow / Keras
- Deep Learning
- Convolutional Neural Networks (CNN)
- Transfer Learning
- Image Classification

## Project Notebooks

| Model | Notebook |
|---|---|
| Xception | 01_Xception.ipynb |
| ResNet50V2 | 02_ResNet50V2.ipynb |
| InceptionV3 | 03_InceptionV3.ipynb |
| NASNetMobile | 04_NASNetMobile.ipynb |
| ConvNeXtLarge | 05_ConvNeXtLarge.ipynb |

## Project Outcome

The five deep learning architectures were implemented to compare their performance in forest fire and smoke image classification.

## Author

Rudhireddy Sai Hasnika

GitHub: https://github.com/rudhireddysaihasnika-max






## Model Performance Comparison

The five deep learning models were evaluated using final test accuracy.

- **Xception:** 98%
- **ResNet50V2:** 97%
- **InceptionV3:** 95%
- **NASNetMobile:** 95%
- **ConvNeXtLarge:** 91%

### Best Performing Model

Xception achieved the highest test accuracy of 98%, followed by ResNet50V2 with 97%.

The results demonstrate the performance of different deep learning architectures for forest fire and smoke image classification.





## Model Performance Visualizations

### Xception

**Accuracy Graph**

![Xception Accuracy](Xception_Accuracy.png)

**Confusion Matrix**

![Xception Confusion Matrix](Xception_confusionMatrix.png)

### ResNet50V2

**Accuracy Graph**

![ResNet50V2 Accuracy](ResNet50V2_Accuracy.png)

**Confusion Matrix**

![ResNet50V2 Confusion Matrix](ResNet50V2_ConfusionMatrix.png)

### InceptionV3

**Accuracy Graph**

![InceptionV3 Accuracy](InceptionV3_Accuracy.png)

**Confusion Matrix**

![InceptionV3 Confusion Matrix](InceptionV3_ConfusionMatrix.png)

### NASNetMobile

**Accuracy Graph**

![NASNetMobile Accuracy](NASNetMobile_Accuracy.png)

**Confusion Matrix**

![NASNetMobile Confusion Matrix](NASNetMobile_ConfusionMatrix.png)

### ConvNeXtLarge

**Accuracy Graph**

![ConvNeXtLarge Accuracy](ConvNeXtLarge_Accuracy.png)

**Confusion Matrix**

![ConvNeXtLarge Confusion Matrix](ConvNeXtLarge_ConfusionMatrix.png)
