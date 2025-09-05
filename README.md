# 🐾 Foreign Body Hernia Detection in Animals using CNN

This project is developed to **detect Foreign Body Hernia in animals** from medical imaging (e.g., X-rays) using **Convolutional Neural Networks (CNNs)**.  

It is inspired by similar works in medical imaging (e.g., pneumonia detection) but is specialized for **animal health**.  

---

## 📌 Project Overview
- **Problem:** Hernia in animals can be misdiagnosed, especially when foreign bodies are involved.  
- **Goal:** Assist veterinarians and researchers by providing an **automated hernia detection tool** using deep learning.  
- **Approach:** Train a CNN model on a dataset of animal X-rays to classify **presence/absence of hernia**.  

---

## ⚙️ Model Architecture
- **Input size:** `224 x 224` pixels (RGB).  
- **Preprocessing:** Data augmentation (rotation, zoom).  
- **CNN Layers:**
  - 5 blocks of **Conv2D → ReLU → MaxPooling**
  - Flatten layer  
  - Dense (Fully Connected) layers  
  - Output layer with **Sigmoid activation** (binary classification: *FB Hernia vs. Normal*)  
- **Optimizer:** Adam  
- **Loss Function:** Binary Crossentropy  
- **Metrics:** Accuracy, Precision, Recall  

---

👉 The final output is a **probability (0 to 1)**:
- Closer to **1 → Hernia (Foreign Body present)**  
- Closer to **0 → Normal (No Hernia detected)** 