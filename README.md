# 🧠 Brain Tumor Binary Classification Using CNN


<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white&style=flat" />
  <img src="https://img.shields.io/badge/TensorFlow-CNN-orange?logo=tensorflow&logoColor=white&style=flat" />
  <img src="https://img.shields.io/badge/Keras-Deep_Learning-red?logo=keras&logoColor=white&style=flat" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat" />
</p>

## 📌 Overview

A deep learning project that uses a **Convolutional Neural Network (CNN)** with TensorFlow and Keras to classify brain MRI images into two categories:

- 🔴 **Yes Tumor** – MRI image containing a tumor.
- 🟢 **No Tumor** – MRI image without a tumor.
  
**Kaggle Dataset:** [Brain Tumor Binary Classification CNN](https://www.kaggle.com/datasets/harini0712/brain-tumor-binary-classification-cnn)

## 🎯 Objectives

- Classify brain MRI images into two categories.
- Perform image preprocessing and normalization.
- Develop and train a CNN model.
- Evaluate training and validation performance.
- Predict tumor presence from MRI images.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| TensorFlow & Keras | Deep learning |
| NumPy | Numerical operations |
| Matplotlib | Visualization |
| Jupyter Notebook | Development |

## 🧠 CNN Architecture

```mermaid
flowchart TD
    A["MRI Image<br/>224 × 224 × 3"] --> B["Conv2D · 32 Filters"]
    B --> C["MaxPooling · 2 × 2"]
    C --> D["Conv2D · 64 Filters"]
    D --> E["MaxPooling · 2 × 2"]
    E --> F["Conv2D · 128 Filters"]
    F --> G["MaxPooling · 2 × 2"]
    G --> H["Flatten"]
    H --> I["Dense · 128 · ReLU"]
    I --> J["Sigmoid · 1 Output"]
    J --> K["Tumor / No Tumor"]
```

## 📂 Dataset

| Dataset | Images | Split |
|---|---:|---:|
| Training | 2,400 | 80% |
| Validation | 600 | 20% |
| **Total** | **3,000** | **100%** |

**Classes:** Yes Tumor and No Tumor.

## ⚙️ Training Configuration

| Parameter | Value |
|---|---|
| Image Size | 224 × 224 |
| Batch Size | 32 |
| Epochs | 10 |
| Optimizer | Adam |
| Loss Function | Binary Crossentropy |
| Metric | Accuracy |
| Output Activation | Sigmoid |

## 📊 Model Performance

| Metric | Result |
|---|---:|
| Training Accuracy | 100% |
| Validation Accuracy | 99.67% |
| Epochs | 10 |

*Results are reported by the notebook. Independent testing is required to assess generalization.*

## 🔍 Prediction

The model predicts one of two classes:

- 🔴 Yes Tumor
- 🟢 No Tumor

The sigmoid output represents the predicted probability for the positive class.

## 💾 Saved Model

**Model filename:** `BrainTumor_12.h5`

The trained model can be loaded for future inference without retraining.

## 📁 Repository Structure

```text
Brain-tumor-binary-classification-CNN/
│
├── brain-tumor-classification-cnn.ipynb
└── README.md
```

## 🚀 Installation & Usage

**1. Clone the repository**

```bash
git clone https://github.com/hariniqo/Brain-tumor-binary-classification-CNN.git
```

**2. Navigate to the project**

```bash
cd Brain-tumor-binary-classification-CNN
```

**3. Install dependencies**

```bash
pip install tensorflow numpy matplotlib jupyter
```

**4. Open the notebook**

```bash
jupyter notebook brain-tumor-classification-cnn.ipynb
```

Run the notebook cells sequentially. Configure the dataset and model paths according to your environment.

## 🔮 Future Improvements

- Add a confusion matrix and classification report.
- Evaluate precision, recall, F1-score and ROC-AUC.
- Test on independent MRI datasets.
- Implement data augmentation.
- Add Grad-CAM visualization.
- Develop a web-based prediction interface.

## ⚠️ Disclaimer

This project is developed for educational and research purposes only. It is not a medical diagnostic system and cannot replace professional medical evaluation.

## 📜 License

Licensed under the **MIT License**.

## 👩‍💻 Author

**Harini R**

⭐ If you find this project useful, consider giving it a star!
