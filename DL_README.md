

# 📷 Deep Learning–Based Image Classification Using MobileNetV2

## 📌 Project Overview

This project implements an **image classification system using Deep Learning and Transfer Learning** with **MobileNetV2**.
The system is designed to classify images efficiently while maintaining high accuracy, even for objects with **subtle visual differences such as transparency and reflectivity**.

In addition to classification, the project also demonstrates **image segmentation using OpenCV’s GrabCut algorithm**, enabling better object isolation from the background before or after classification.

This project highlights the practical use of **lightweight CNN architectures**, making it suitable for **resource-constrained environments**.

---

## 🎯 Objectives

* Implement image classification using **MobileNetV2**
* Apply **transfer learning** for faster training and better performance
* Preprocess and normalize image datasets efficiently
* Visualize predictions on test images
* Perform **object segmentation** using the GrabCut algorithm
* Reduce computational complexity while maintaining accuracy

---

## 🧠 Key Concepts Used

* Convolutional Neural Networks (CNNs)
* Transfer Learning
* Feature Extraction
* Image Preprocessing & Augmentation
* Object Segmentation
* Real-world image prediction and visualization

---

## 🛠️ Technologies Used

* **Python**
* **TensorFlow & Keras**
* **MobileNetV2 (Pre-trained Model)**
* **OpenCV**
* **NumPy**
* **Matplotlib**

---

## 🏗️ System Architecture

```
Input Image
     ↓
Image Preprocessing
     ↓
MobileNetV2 (Pre-trained CNN)
     ↓
Feature Extraction
     ↓
Custom Classification Layers
     ↓
Prediction Output
     ↓
(Optional) GrabCut Segmentation
```

---

## 🧩 Model Architecture – MobileNetV2

MobileNetV2 is a **lightweight and efficient CNN architecture** designed for mobile and embedded vision applications.

### Key Features:

* Depthwise separable convolutions
* Inverted residual blocks
* Linear bottlenecks
* Reduced number of parameters

### Architecture Components:

* **Initial Convolution Layer**
  32 filters with stride 2

* **Inverted Residual Blocks**
  Efficient feature extraction with reduced computation

* **Final Convolution Layer**
  1×1 convolution with 1280 filters

* **Global Average Pooling**

* **Fully Connected Layer**
  Softmax activation for classification

---

## 🧪 Dataset Handling

* Images are loaded using TensorFlow’s dataset pipeline
* Automatic batching and parallel loading using `AUTOTUNE`
* Input images are preprocessed using:

* Labels are encoded automatically
* Dataset is split into:

  * Training set
  * Validation set

---

## ✂️ Image Segmentation (GrabCut)

The project includes **object segmentation using OpenCV’s GrabCut algorithm** to separate the foreground object (e.g., bottle) from the background.

### Steps:

1. Read image using OpenCV
2. Convert color space (BGR → RGB)
3. Initialize mask and background/foreground models
4. Apply GrabCut
5. Extract segmented object

This improves focus on the object and reduces background noise.

---


## ⚙️ Software Requirements

### 🖥️ Operating System

* Windows 10 / 11
* Ubuntu / Linux
* macOS

### 🧑‍💻 Programming Language

* **Python 3.7 – 3.10**

| Library     | Purpose                         |
| ----------- | ------------------------------- |
| TensorFlow  | Deep learning framework         |
| Keras       | Model building & training       |
| MobileNetV2 | Transfer learning model         |
| OpenCV      | Image processing & segmentation |
| NumPy       | Numerical computations          |
| Matplotlib  | Visualization                   |

---

## 🖥️ Hardware Requirements

### 🔹 Minimum Requirements

* **Processor:** Intel i3 / AMD Ryzen 3
* **RAM:** 4 GB
* **Storage:** 1–2 GB free space
* **GPU:** Not mandatory

### 🔹 Recommended Requirements

* **Processor:** Intel i5 / Ryzen 5 or higher
* **RAM:** 8 GB or more
* **GPU:** NVIDIA GPU (optional, for faster training)
* **Storage:** SSD preferred

---

## 📊 Results

* Efficient image classification with reduced training time
* High accuracy using transfer learning
* Successful object segmentation using GrabCut
* Suitable for real-time and low-resource applications

---

## 🚀 Future Enhancements

* Add more object classes
* Deploy as a web application
* Integrate real-time camera input
* Improve segmentation using deep learning–based methods
* Convert model to TensorFlow Lite for mobile devices


