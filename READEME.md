# TD3: Vision Transformer (ViT)

## Overview

This project explores the implementation of a **Vision Transformer (ViT)** for image classification. Initially, the model is trained on the **MNIST dataset**, followed by an extended experiment on the **CIFAR-10 dataset** to evaluate its generalization. The notebook provides code for training, validation, and testing.

## Datasets

- **MNIST**: Handwritten digits dataset (28×28 grayscale images).
- **CIFAR-10**: 10-class dataset of color images (32×32 RGB images).

## Objectives

1. Implement a **Vision Transformer** (ViT) for image classification.
2. Train and evaluate the model on **MNIST**.
3. Adapt and train the model on **CIFAR-10** with:
   - A validation set to monitor overfitting.
   - Token size of **16** and **4 encoder blocks**.
   - Performance evaluation on unseen data.

## Model Architecture

- **Patch Extraction**: Images are divided into small patches.
- **Linear Embedding**: Patches are projected into a higher-dimensional space.
- **Positional Encoding**: Spatial information is incorporated.
- **Transformer Encoder**: Includes **4 blocks**, each with self-attention and feedforward layers.
- **Classification Head**: Fully connected layer for final predictions.

## Dependencies

Install required libraries using:

```bash
pip install torch torchvision numpy scikit-learn
```

## Training & Evaluation

### **MNIST Experiment**

The Vision Transformer is trained and tested on MNIST.

### **CIFAR-10 Experiment**

To evaluate generalization, the ViT model is trained on **CIFAR-10** with the following modifications:

- **Data Augmentation**: Random horizontal flipping.
- **Validation Set**: 10% of training data used for validation.
- **Model Configuration**:
  - Token size: **16**
  - Encoder blocks: **4**
  - Number of attention heads: **4**
  - Learning rate: **0.001**
  - Optimizer: **Adam**
  - Loss function: **CrossEntropyLoss**
  - Training epochs: **20**

### **Results on CIFAR-10**

- **Validation Accuracy** improved from **28.18%** in early epochs to **46.46%** after 20 epochs.
- **Test Accuracy** reached **46.67%**.

### **Conclusion**

The experiment shows that **ViT struggles to achieve high accuracy on CIFAR-10**, reaching only **46.67% test accuracy**. This suggests that ViT may not be the best choice for small datasets like CIFAR-10, mainly because:

1. **Lack of Pretraining** – ViTs perform better when pretrained on large datasets (e.g., ImageNet) before fine-tuning.
2. **Small Dataset Size** – Transformers require a lot of data to learn meaningful representations, whereas CIFAR-10 has only 50,000 training samples.
3. **Patch Size Limitation** – The 32×32 images are divided into only 16 patches (8×8 each), which may not be enough for the self-attention mechanism to extract rich features.
4. **No Inductive Bias** – Unlike CNNs, ViTs lack spatial biases, making them harder to train on small datasets without extensive augmentation.

### **Final Thoughts**

ViT is a powerful model but may not be the best option for CIFAR-10 unless **pretraining, stronger data augmentation, or hybrid architectures (like CNN + ViT) are used**. For small datasets, CNN-based models like **ResNet or EfficientNet** typically provide better results. 🚀

