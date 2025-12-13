# qulacs-vs-qulacs-osaka-benchmark

This repository contains a **benchmark comparison** between **Qulacs** and **Qulacs-Osaka** for quantum machine learning tasks. The benchmark evaluates the **performance** and **speed** of both libraries in training a **Variational Quantum Circuit (VQC)** on the **Moons dataset**.

---

## Overview

In this project, we compare the performance of the two libraries, **Qulacs** and **Qulacs-Osaka**, in training a quantum machine learning model. We focus on:

- **Accuracy**: How well the model performs at classifying data after training.
- **Training Speed**: How quickly each library converges to an optimal model.

Both libraries implement the **Variational Quantum Circuit (VQC)** model using a **feature map** encoding classical data and variational layers for model training. The model is evaluated on the **Moons dataset** for binary classification tasks.

---
## Benchmark Results

### Confusion Matrix
![Confusion Matrix](confusion_matrix.jpg)

This shows the confusion matrix for the classification performance on the test set.

### Training Curves (Qulacs vs Qulacs-Osaka)
![Training Curve 1](training_curve_1.jpg)

This is the training curve for **Qulacs** showing the accuracy over time.

![Training Curve 2](training_curve_2.jpg)

This is the training curve for **Qulacs-Osaka** showing the accuracy over time.
---
## Libraries Compared

### Qulacs
- **Qulacs** is a high-performance quantum computing library that allows the construction and simulation of quantum circuits. It's designed for scalability and flexibility.
- The **standard Qulacs** model is implemented to benchmark its performance on the **Moons dataset** using quantum machine learning techniques.

### Qulacs-Osaka
- **Qulacs-Osaka** is an optimized version of **Qulacs** designed for faster computation, particularly in **parametric quantum circuits**.
- It is **2.18x faster** than the standard **Qulacs** implementation when evaluated on the same dataset and training conditions.

---

## Experiment Setup

### Model Architecture
The model consists of:
1. **Feature Map**: Encodes classical data into a quantum state using **RY** and **RZ** gates.
2. **Variational Layer**: Contains **RX**, **RY**, **RZ** gates for parameter optimization and **CNOT** gates for entanglement.

### Training
- **Optimizer**: Adam optimizer
- **Gradient Calculation**: Parameter shift rule for gradient calculation
- **Epochs**: The model is trained for **50 epochs** initially, and then extended to **1000 epochs** for benchmarking.

### Dataset
- The **Moons dataset** is used for binary classification tasks, where the data is split into training and testing sets.
- Features are normalized using **StandardScaler** from **scikit-learn**.

---

## Key Findings

1. **Training Time**:  
   **Qulacs-Osaka** significantly outperforms **Qulacs** in terms of **speed**. When both libraries are trained for the same duration, **Qulacs-Osaka** completes the task in **2.18x less time**.

2. **Model Convergence**:  
   Both libraries showed similar **convergence behavior** with respect to accuracy, indicating that while **Qulacs-Osaka** is faster, it doesn't sacrifice performance for speed.

3. **Optimal Training Setup**:  
   Both libraries were benchmarked with the same model setup, and results were compared across various training durations (50 epochs and 1000 epochs).

---

## Usage

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/qulacs-vs-qulacs-osaka-benchmark.git
   cd qulacs-vs-qulacs-osaka-benchmark
