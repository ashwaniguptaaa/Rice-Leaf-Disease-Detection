# 🌾 Rice Leaf Disease Detection Using Deep Learning

## 📌 Project Overview

Rice Leaf Disease Detection is a deep learning project that focuses on identifying diseases in rice leaves using image classification techniques.

The project uses Convolutional Neural Networks (CNN) and Transfer Learning with MobileNetV2 to classify rice leaf images into three disease categories.

The main objective is to explore how deep learning can help identify rice leaf diseases from images.

## 🎯 Objectives

- Understand and preprocess rice leaf image data.
- Build a basic CNN model for image classification.
- Apply data augmentation to improve model training.
- Use MobileNetV2 for transfer learning.
- Compare the performance of different deep learning models.

## 📂 Dataset

The dataset contains **119 rice leaf images** belonging to three classes:

1. Bacterial Leaf Blight
2. Brown Spot
3. Leaf Smut

The dataset was divided into training, validation, and testing sets using stratified splitting.

| Dataset | Images |
|---|---:|
| Training | 83 |
| Validation | 18 |
| Testing | 18 |
| **Total** | **119** |

## ⚙️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn
- OpenCV
- Jupyter Notebook

## 🧠 Models Implemented

Three deep learning experiments were conducted:

### 1. Basic CNN with Data Augmentation
A Convolutional Neural Network trained using image augmentation techniques such as rotation, shifting, zooming, and horizontal flipping.

### 2. Basic CNN without Data Augmentation
A basic CNN trained without applying data augmentation to compare its performance with the augmented model.

### 3. MobileNetV2 Transfer Learning
A pretrained MobileNetV2 model with ImageNet weights was used as a feature extractor. A custom classification head was added to classify the three rice leaf disease categories.

## 🔬 Project Workflow

1. Dataset loading and exploration
2. Image preprocessing and resizing
3. Label encoding
4. Training, validation, and testing split
5. Data augmentation
6. CNN model development
7. MobileNetV2 transfer learning
8. Model training and evaluation
9. Performance comparison

## 📊 Model Evaluation

The models were evaluated using:

- Accuracy
- Loss
- Precision
- Recall
- F1-score
- Confusion Matrix

The experiments showed that MobileNetV2 performed better than the basic CNN models in the recorded comparison.

However, the dataset and test set are small, so the results should be considered preliminary rather than evidence of real-world performance.

## 💡 Key Learnings

Through this project, I learned:

- How to work with image datasets.
- Image preprocessing and normalization.
- Building CNN architectures using TensorFlow and Keras.
- Applying data augmentation.
- Implementing transfer learning using MobileNetV2.
- Evaluating classification models.
- Comparing deep learning model performance.

## ⚠️ Limitations

- The dataset contains a limited number of images.
- The test set contains only 18 images.
- Model performance needs to be validated using a larger and more diverse dataset.
- Further testing is required before considering real-world agricultural use.

## 🚀 Future Improvements

- Collect a larger rice leaf disease dataset.
- Experiment with additional pretrained models.
- Improve model generalization.
- Develop a web application for rice leaf disease prediction.
- Test the model on real-world rice leaf images.

## 👨‍💻 Author

**Ashwani Gupta**

- GitHub: [@ashwaniguptaaa](https://github.com/ashwaniguptaaa)
- LinkedIn: [Ashwani Gupta](https://www.linkedin.com/in/ashwaniguptaaa/)

---

⭐ If you find this project interesting, consider giving the repository a star!
