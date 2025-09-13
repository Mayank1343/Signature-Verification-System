# Signature Verification System

## Overview

The **Signature Verification System** is a deep learning-based project designed to automatically verify the authenticity of signatures. The system leverages Convolutional Neural Networks (CNNs) to distinguish between genuine and forged signatures, making it applicable in areas like banking, legal documentation, and identity verification.

## Features

- **Signature Verification**: Classifies signatures as genuine or forged.
- **Deep Learning Model**: Uses CNNs to process and classify signature images.
- **High Accuracy**: Achieved high performance with precision, recall, and F1-score.
  
## Table of Contents

1. [Project Setup](#project-setup)
2. [System Requirements](#system-requirements)
3. [Dependencies](#dependencies)
4. [Model Architecture](#model-architecture)
5. [Training the Model](#training-the-model)
6. [Testing and Evaluation](#testing-and-evaluation)
7. [Performance Metrics](#performance-metrics)
8. [Future Work](#future-work)
9. [License](#license)

---

## Project Setup

To set up this Signature Verification System locally, follow these steps:

1. Clone or download the repository:
    ```bash
    git clone <repository_url>
    ```

2. Navigate to the project folder:
    ```bash
    cd Signature-Verification-System
    ```

3. Install the required dependencies:
    ```bash
    pip install -r requirements.txt
    ```

4. Ensure your dataset contains signature images (genuine and forged) organized into respective folders.

5. Train the model:
    ```bash
    python train_model.py
    ```

6. After training, use the trained model to make predictions on new signature images.

---

## System Requirements

- **Operating System**: Windows/Linux/MacOS
- **Python Version**: 3.6 or higher
- **RAM**: Minimum 8 GB (16 GB recommended)
- **GPU**: CUDA-enabled GPU (for faster training)

---

## Dependencies

The following Python libraries are required to run this project:

- TensorFlow
- OpenCV
- NumPy
- Matplotlib
- Pandas
- Scikit-learn

To install all dependencies, run:

```bash
pip install -r requirements.txt
