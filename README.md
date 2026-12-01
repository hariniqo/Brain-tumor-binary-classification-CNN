
# 🧠 Brain Tumor Binary Classification Using CNN

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?logo=python" />
  <img src="https://img.shields.io/badge/TensorFlow-Deep_Learning-orange?logo=tensorflow" />
  <img src="https://img.shields.io/badge/Keras-CNN-red?logo=keras" />
  <img src="https://img.shields.io/badge/Status-Completed-success" />
  <img src="https://img.shields.io/badge/License-MIT-green" />
</p>

## 📌 Project Overview

This project implements a **Convolutional Neural Network (CNN)** using TensorFlow and Keras to classify brain MRI images into two categories:

- 🔴 **Yes Tumor** — MRI image containing a brain tumor.
- 🟢 **No Tumor** — MRI image without a brain tumor.

The model learns visual patterns from MRI images and performs binary classification using deep learning.

---

## 🎯 Objectives

- Develop a CNN model for brain MRI image classification.
- Perform image preprocessing and normalization.
- Train a deep learning model using labeled MRI images.
- Evaluate model performance using training and validation accuracy.
- Predict tumor presence from unseen MRI images.
- Save the trained model for future inference.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| TensorFlow | Deep learning framework |
| Keras | CNN model development |
| NumPy | Numerical computations |
| Matplotlib | Visualization |
| Jupyter Notebook | Model development and experimentation |

---

## 🧠 CNN Architecture

The model uses a sequential CNN architecture.

```mermaid
flowchart TD
    A["MRI Image<br/>224 × 224 × 3"] --> B["Conv2D<br/>32 Filters · ReLU"]
    B --> C["MaxPooling2D"]
    C --> D["Conv2D<br/>64 Filters · ReLU"]
    D --> E["MaxPooling2D"]
    E --> F["Conv2D<br/>128 Filters · ReLU"]
    F --> G["MaxPooling2D"]
    G --> H["Flatten"]
    H --> I["Dense Layer<br/>128 Neurons · ReLU"]
    I --> J["Output Layer<br/>1 Neuron · Sigmoid"]
    J --> K["Binary Classification"]
```

### Model Configuration

| Layer | Configuration |
|---|---|
| Input | 224 × 224 × 3 |
| Conv2D – 1 | 32 filters, 3 × 3, ReLU |
| MaxPooling2D – 1 | 2 × 2 |
| Conv2D – 2 | 64 filters, 3 × 3, ReLU |
| MaxPooling2D – 2 | 2 × 2 |
| Conv2D – 3 | 128 filters, 3 × 3, ReLU |
| MaxPooling2D – 3 | 2 × 2 |
| Flatten | Feature extraction |
| Dense | 128 neurons, ReLU |
| Output | 1 neuron, Sigmoid |

---

## 📂 Dataset

The dataset contains brain MRI images divided into two classes:

| Class | Description |
|---|---|
| 🔴 Yes Tumor | MRI images with tumor |
| 🟢 No Tumor | MRI images without tumor |

### Dataset Distribution

| Dataset | Images | Percentage |
|---|---:|---:|
| Training | 2,400 | 80% |
| Validation | 600 | 20% |
| **Total** | **3,000** | **100%** |

---

## ⚙️ Model Training

### Training Parameters

| Parameter | Value |
|---|---|
| Image Size | 224 × 224 |
| Batch Size | 32 |
| Epochs | 10 |
| Optimizer | Adam |
| Loss Function | Binary Crossentropy |
| Evaluation Metric | Accuracy |
| Activation Function | ReLU |
| Output Activation | Sigmoid |

### Training Workflow

1. Load the MRI image dataset.
2. Resize images to 224 × 224 pixels.
3. Prepare training and validation datasets.
4. Build the CNN architecture.
5. Compile the model.
6. Train for 10 epochs.
7. Evaluate validation performance.
8. Save the trained model.

---

## 📊 Model Performance

The notebook reported the following results:

| Metric | Result |
|---|---:|
| Training Accuracy | 100% |
| Validation Accuracy | 99.67% |
| Epochs | 10 |

> ⚠️ These are notebook-reported results. High validation accuracy does not necessarily indicate clinical reliability. Further evaluation on independent datasets is required.

---

## 🔍 Prediction

The trained CNN accepts a brain MRI image and predicts one of the following classes:

- 🔴 **Yes Tumor**
- 🟢 **No Tumor**

The sigmoid output represents the model's predicted probability for the positive class.

---

## 💾 Model Saving

The trained model is saved in HDF5 format:

```text
BrainTumor_12.h5
```

This saved model can be loaded later for inference without retraining.

---

## 📁 Repository Structure

```text
Brain-tumor-binary-classification-CNN/
│
├── Day1.ipynb
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
│
├── models/
│   └── BrainTumor_12.h5
│
└── results/
    ├── training_accuracy.png
    ├── validation_accuracy.png
    └── prediction_results.png
```

---

## 🚀 Installation & Usage

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Brain-tumor-binary-classification-CNN.git
```

### 2. Navigate to the Project

```bash
cd Brain-tumor-binary-classification-CNN
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Notebook

```bash
jupyter notebook Day1.ipynb
```

Run the notebook cells sequentially to train, evaluate, and test the model.

---

## 📦 Requirements

```text
tensorflow
numpy
matplotlib
jupyter
```

---

## 🔮 Future Improvements

- Add a confusion matrix.
- Evaluate precision, recall, F1-score, and ROC-AUC.
- Test on independent MRI datasets.
- Implement data augmentation.
- Add Grad-CAM visualization for model explainability.
- Develop a web interface for MRI image prediction.
- Improve generalization and reduce overfitting.
- Explore transfer learning using pretrained models.

---

## ⚠️ Disclaimer

This project is developed for **educational and research purposes only**.

It is not a medical diagnostic system and must not be used as a substitute for professional medical evaluation, radiological interpretation, or clinical diagnosis.

---

## 📜 License

This project is licensed under the **MIT License**.

You are free to use, modify, distribute, and contribute to this project in accordance with the MIT License.

---

## 👩‍💻 Author

**Harini R**

---

⭐ If you find this project useful, consider giving the repository a star!
