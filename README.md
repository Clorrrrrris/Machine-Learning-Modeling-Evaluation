# Machine Learning Modeling & Evaluation

A collection of machine learning and deep learning projects exploring regression, classification, neural network optimization, NLP, and reproducibility analysis across multiple datasets and model architectures.

## Overview

This repository contains four team machine learning projects completed during my undergraduate studies at McGill. They investigate both traditional machine learning algorithms and modern deep learning approaches across computer vision, NLP, and tabular data tasks.

The work emphasizes:
- model evaluation and benchmarking
- hyperparameter optimization
- neural network architecture analysis
- training stability and convergence
- interpretability and reproducibility
- comparative analysis between classical ML and deep learning systems

---

# Projects

## 1. Linear & Logistic Regression Analysis (`01-linear-logistic-regression/`)

Implemented and evaluated linear regression and logistic regression models on the Boston Housing and Wine datasets.

### Results

- Achieved strong classification performance on the Wine dataset with logistic regression
- Identified optimal minibatch sizes (32/64) and learning-rate configurations
- Analyzed overfitting behavior through train/test MSE comparison and cross-validation

### Tech Stack

- Python
- NumPy
- scikit-learn
- matplotlib
- pandas

---

## 2. Neural Network Optimization for Image Classification (`02-neural-network-image-classification/`)

Explored the effects of neural-network architectures, initialization methods, regularization, normalization, and optimizers on Fashion-MNIST and CIFAR-10 image classification tasks.

### Results

- CNN outperformed MLP by:
  - ~3.5% on Fashion-MNIST
  - ~19% on CIFAR-10
- Xavier and Kaiming initialization significantly improved convergence stability
- Adam optimizer improved convergence speed and final accuracy compared to SGD

### Tech Stack

- Python
- PyTorch
- torchvision
- NumPy
- matplotlib

---

## 3. Emotion Classification with Naive Bayes & BERT (`03-emotion-classification-bert/`)

Built and compared traditional machine learning and transformer-based NLP pipelines for emotion classification on the Emotion dataset.

### Results

- BERT reached 92.85% test accuracy, versus 76.25% for the Naive Bayes baseline
- A lighter fine-tuned BERT variant kept 92.75% accuracy while cutting execution time from 313 s to 162 s
- Analyzed attention between words and class tokens for correctly and incorrectly classified examples
- Identified optimal Laplace smoothing and feature-selection configurations for Naive Bayes

### Tech Stack

- Python
- PyTorch
- HuggingFace Transformers
- scikit-learn
- CountVectorizer
- matplotlib

---

## 4. Reproducibility Study of Deep Neural Decision Trees (`04-dndt-reproducibility/`)

Conducted a reproducibility analysis of the "Deep Neural Decision Trees" paper by comparing DNDT, traditional decision trees, and neural networks on tabular datasets.

### Results

- Reproduced 100% classification accuracy on the Iris dataset
- Observed significant DNDT performance degradation on complex Breast Cancer datasets
- Analyzed scalability limitations and overfitting behavior of hybrid neural-tree architectures

### Tech Stack

- Python
- PyTorch
- scikit-learn
- Google Colab
- matplotlib

---

# Repository Structure

```text
01-linear-logistic-regression/          # Regression and classification analysis
02-neural-network-image-classification/ # Neural-network optimization experiments
03-emotion-classification-bert/         # NLP emotion classification with BERT
04-dndt-reproducibility/                # DNDT reproducibility study
