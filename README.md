# Facial Emotion Recognition Using a CNN

A deep learning model that classifies facial expressions into 7 emotions: angry, disgust, fear, happy, neutral, sad and surprise.

## Overview
- Trained a Convolutional Neural Network (CNN) on the FER-2013 dataset.
- Built a full workflow: data preparation, model training, evaluation and prediction visualization.

## Dataset
- [FER-2013](https://www.kaggle.com/datasets/msambare/fer2013): 48×48 grayscale face images labeled with 7 emotions.

## Preprocessing
- Resizing and normalization of face images.
- Data augmentation (transformations) to improve robustness and generalization.

## Evaluation
- Accuracy and loss curves to track training and validation performance.
- Confusion matrix and classification report to analyze performance per emotion class.
- Visualization of model predictions on sample images.

## Tech Stack
Python · TensorFlow/Keras · CNN · OpenCV

## Future Work
- Try transfer learning with pretrained models (e.g. VGG16, ResNet).
- Add real-time emotion detection from webcam video using OpenCV.
