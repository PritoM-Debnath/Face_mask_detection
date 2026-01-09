# Face Mask Detection using CNN and OpenCV

This project implements a real-time face mask detection system using a Convolutional Neural Network (CNN) and OpenCV. The system can identify whether a person is wearing a mask or not through a live webcam feed.

## Features
- Custom CNN architecture built with Keras/TensorFlow.
- Real-time detection using OpenCV's Haar Cascade for face localization.
- Support for two categories: `with mask` and `without mask`.

## Repository Contents
- **Training.ipynb**: Contains the code for data preprocessing, model architecture, and training.
- **Detection_mask.ipynb**: Script for real-time inference using a saved model and webcam.
- **haarcascade_frontalface_default.xml**: Pre-trained Haar Cascade model for face detection.

## Prerequisites
Ensure you have Python installed. You will need the following libraries:
- TensorFlow/Keras
- OpenCV
- NumPy
- Scikit-learn

You can install them using:
```bash
pip install tensorflow opencv-python numpy scikit-learn
