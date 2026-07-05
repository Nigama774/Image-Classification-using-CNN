# Image-Classification-using-CNN
Transfer learning on MobileNetV2 for Image Classification

## Overview

In this project, MobileNetV2 is trained through transfer learning for the purpose of Image Classification of Cats Vs Dogs.
The trained model is saved as cats_dogs_mobilenetv2.keras uploaded in here. This can be directly loaded in colab for the purpose of further evaluation or to predict cats or dogs classes
The accuracy plots and Confusion Matrix are uploaded as well.

### Test Accuracy

The training has reached an accuracy of **97.6%**

## Dataset

The dataset is organized into three directories : dataset folder containing train, test, validation folders each containing cats, dogs folders. It contains 400 training images, 86 validation images and 86 test images. 

## Model Architecture

- Pre-trained MobileNetV2 (ImageNet weights)
- Transfer Learning
- Global Average Pooling Layer
- Dropout (0.3)
- Dense Output Layer with Sigmoid Activation

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn

## Training

- Image Size: 224 × 224
- Batch Size: 32
- Epochs: 5
- Optimizer: Adam
- Loss Function: Binary Crossentropy

Image augmentation was applied to the training images using rotation, horizontal flipping, and zooming.

### Test Accuracy

**97.6%**

The trained model was evaluated using:

- Test Accuracy
- Confusion Matrix
- Classification Report
- Training and Validation Accuracy Curves
- Training and Validation Loss Curves

## Results

Training MobileNetV2 through transfer learning achieved high classification accuracy than a CNN trained from scratch. It also required comparitively fewer images for training.



