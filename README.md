# CNN-Based Image Deblurring

This project investigates the application of **Convolutional Neural Networks (CNNs)** in the task of **image deblurring**.  
The goal of the study is to restore images that have been degraded by **Gaussian blur** of a specific intensity using deep learning models. By recovering lost image details, the project aims to improve overall image quality that is degraded due to blur.

---

# Project Objectives

The main objectives of this project are:

- Apply **deep learning techniques** to restore blurred images.
- Investigate the effectiveness of **CNN architectures** for image deblurring.
- Compare the performance of different CNN models in recovering image details.
- Evaluate reconstruction quality using quantitative metrics such as **PSNR**.

---

# Model Architectures

Several CNN architectures were trained and compared in this study:

### SRCNN
A classic **Super-Resolution Convolutional Neural Network** architecture used as the baseline model for image restoration.

### DeblurCNN_RES
An improved CNN architecture that introduces **residual connections** to enhance gradient propagation and improve feature learning capability during training.

### SuperResCNN
A model that incorporates **multi-layer feature fusion** to strengthen the network's ability to recover fine image details.

The performance differences among these models were analyzed in terms of their effectiveness in restoring blurred images.

---

# Methodology

## Data Preparation

A data preprocessing pipeline was established to generate training data.

The process includes:

- Starting with **clear images**
- Applying **Gaussian blur** to simulate degraded images
- Using the blurred images as inputs and the original images as ground truth targets

This approach allows the models to learn how to reconstruct clear images from blurred inputs.

---

## Model Training

The CNN models were implemented and trained using the **PyTorch deep learning framework**.

Key components of the training process include:

- **Loss Function:** Mean Squared Error (MSE)
- **Optimizer:** Adam Optimizer
- **Training Framework:** PyTorch

---

## Evaluation Metrics

Model performance was evaluated using:

- **Loss values during training**
- **PSNR (Peak Signal-to-Noise Ratio)**

PSNR is commonly used to measure the **quality of reconstructed images**, where higher values indicate better restoration performance.

---

# Key Findings

Through training and evaluation of multiple CNN architectures, the study analyzes how different network designs influence image restoration performance.

The project demonstrates:

- The effectiveness of CNNs in recovering details from blurred images
- The advantages of **residual connections** in improving training stability
- The benefit of **feature fusion strategies** for enhancing reconstruction quality

---

# Technologies Used

- Python
- PyTorch
- NumPy
- OpenCV
- Matplotlib

---

# Key Topics

- Image Deblurring
- Convolutional Neural Networks (CNN)
- Deep Learning for Image Restoration
- Gaussian Blur Simulation
- PSNR Evaluation
- Computer Vision
