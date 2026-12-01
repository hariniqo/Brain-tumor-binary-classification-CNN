# 🧠 Brain Tumor Binary Classification Using CNN

<div align="center">

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Deep_Learning-orange?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-CNN-red?logo=keras&logoColor=white)
![Classification](https://img.shields.io/badge/Task-Binary_Classification-purple)
![Status](https://img.shields.io/badge/Project-Completed-success)

### 🔬 Deep Learning-Based Brain MRI Image Classification

**An image classification project that uses a Convolutional Neural Network (CNN) to classify brain MRI images into two categories: Tumor and No Tumor.**

</div>

---

## 📌 Project Overview

This project implements a **Binary Brain Tumor Classification System** using a Convolutional Neural Network (CNN) developed with TensorFlow and Keras.

The model processes brain MRI images, performs image preprocessing, extracts important visual features through convolutional layers, and predicts whether the input image belongs to the **Yes Tumor** or **No Tumor** category.

The project demonstrates a complete deep learning workflow, including dataset loading, image preprocessing, training, validation, model saving, loading, and prediction on a new image.

---

## 🎯 Objective

The main objective is to develop a CNN-based image classification model that learns visual patterns from brain MRI images and classifies them into two categories:

| Class | Description |
|---|---|
| 🟢 **No Tumor** | MRI image belonging to the non-tumor class |
| 🔴 **Yes Tumor** | MRI image belonging to the tumor class |

This project explores the application of deep learning and computer vision techniques to medical image classification.

---

## ✨ Features

- 🧠 Binary classification of brain MRI images
- 🔬 CNN-based image feature extraction
- 🖼️ Image resizing and normalization
- 📂 Dataset loading from directory structure
- 🔀 Training and validation dataset splitting
- ⚙️ TensorFlow/Keras model development
- 📈 Model training for 10 epochs
- 💾 Trained model saving in HDF5 format
- 🔄 Model loading for inference
- 🔍 Prediction on new brain MRI images
- 📊 Training and validation accuracy monitoring

---

## 🧰 Tech Stack

| Technology | Purpose |
|---|---|
| 🐍 Python | Programming language |
| 🧠 TensorFlow | Deep learning framework |
| 🔧 Keras | CNN model development |
| 🔢 NumPy | Numerical computations |
| 📊 Matplotlib | Image visualization |
| 📓 Jupyter Notebook | Development environment |
| ☁️ Google Colab | Model training environment |
| 💾 Google Drive | Dataset and model storage |

---

## 🗂️ Project Structure

```text
brain-tumor-binary-classification-cnn/
│
├── 📓 Day1.ipynb
│   └── Complete model implementation
│
├── 📄 README.md
│   └── Project documentation
│
├── 📄 requirements.txt
│   └── Python dependencies
│
├── 📁 dataset/
│   ├── 🟢 no_tumor/
│   │   └── MRI images
│   │
│   └── 🔴 tumor/
│       └── MRI images
│
├── 📁 models/
│   └── BrainTumor_12.h5
│
└── 📁 results/
    └── Training results and prediction examples
```

> The dataset and trained model may be stored separately and are not necessarily included in this GitHub repository.

---

## 📂 Dataset

The model uses a directory-based image dataset named `tumor_data`.

### Dataset Configuration

| Parameter | Value |
|---|---|
| Dataset directory | `tumor_data` |
| Total images | 3,000 |
| Training images | 2,400 |
| Validation images | 600 |
| Training split | 80% |
| Validation split | 20% |
| Number of classes | 2 |
| Classification type | Binary |

### Dataset Split

<div align="center">

| 🟦 Training Dataset | 🟨 Validation Dataset |
|:---:|:---:|
| **2,400 Images** | **600 Images** |
| **80%** | **20%** |

</div>

The dataset is divided using the `validation_split=0.2` parameter in `ImageDataGenerator`.

### Dataset Directory Format

```text
tumor_data/
│
├── no_tumor/
│   ├── image_001.jpg
│   ├── image_002.jpg
│   └── ...
│
└── tumor/
    ├── image_001.jpg
    ├── image_002.jpg
    └── ...
```

The folder names determine the class labels assigned by the image generator. Verify the generated `class_indices` before relying on the numeric prediction mapping.

---

## 🖼️ Image Preprocessing

Images are preprocessed before being passed into the CNN model.

### Preprocessing Steps

1. 📥 Load MRI images from the dataset directory.
2. 📏 Resize images to `224 × 224` pixels.
3. 🎨 Convert images to RGB format.
4. 🔢 Convert images into numerical arrays.
5. 📉 Normalize pixel values from `0–255` to `0–1`.
6. 🧠 Feed preprocessed images into the CNN model.

### Preprocessing Configuration

```python
IMG_SIZE = 224
BATCH_SIZE = 32
```

Normalization:

```python
rescale = 1./255
```

---

## 🧠 CNN Model Architecture

The project uses a Sequential Convolutional Neural Network architecture.

### Architecture Flow

```mermaid
flowchart TD
    A["🖼️ Input MRI Image<br/>224 × 224 × 3"] --> B["Conv2D<br/>32 Filters · ReLU"]
    B --> C["MaxPooling2D<br/>2 × 2"]
    C --> D["Conv2D<br/>64 Filters · ReLU"]
    D --> E["MaxPooling2D<br/>2 × 2"]
    E --> F["Conv2D<br/>128 Filters · ReLU"]
    F --> G["MaxPooling2D<br/>2 × 2"]
    G --> H["Flatten"]
    H --> I["Dense Layer<br/>128 Neurons · ReLU"]
    I --> J["Output Layer<br/>1 Neuron · Sigmoid"]
    J --> K{"Prediction"}
    K --> L["🟢 No Tumor"]
    K --> M["🔴 Yes Tumor"]
```

### Layer Details

| Layer | Configuration | Function |
|---|---|---|
| Input | `224 × 224 × 3` | Receives MRI image |
| Conv2D | 32 filters, 3 × 3 | Extracts initial image features |
| MaxPooling2D | 2 × 2 | Reduces spatial dimensions |
| Conv2D | 64 filters, 3 × 3 | Extracts deeper features |
| MaxPooling2D | 2 × 2 | Downsampling |
| Conv2D | 128 filters, 3 × 3 | Learns advanced features |
| MaxPooling2D | 2 × 2 | Downsampling |
| Flatten | — | Converts feature maps into a vector |
| Dense | 128 neurons | Feature learning |
| Output | 1 neuron, Sigmoid | Binary classification |

---

## ⚙️ Model Training Configuration

| Parameter | Value |
|---|---|
| Model | Sequential CNN |
| Optimizer | Adam |
| Loss function | Binary Crossentropy |
| Evaluation metric | Accuracy |
| Epochs | 10 |
| Batch size | 32 |
| Image dimensions | 224 × 224 |
| Input channels | 3 |
| Output neurons | 1 |
| Activation function | Sigmoid |

### Model Compilation

```python
model.compile(
    optimizer='adam',
    loss='binary_crossentropy',
    metrics=['accuracy']
)
```

### Model Training

```python
model.fit(
    train_generator,
    epochs=10,
    validation_data=val_generator,
    batch_size=32
)
```

---

## 📊 Training Results

The following results are taken from the actual training logs in the notebook.

### Accuracy Progress

| Epoch | Training Accuracy | Validation Accuracy |
|:---:|---:|---:|
| 1 | 78.92% | 86.67% |
| 2 | 92.96% | 96.00% |
| 3 | 96.17% | 97.17% |
| 4 | 98.67% | 98.50% |
| 5 | 99.42% | 99.33% |
| 6 | 99.75% | 99.67% |
| 7 | 100.00% | 99.83% |
| 8 | 100.00% | 99.83% |
| 9 | 100.00% | 99.67% |
| 10 | 100.00% | 99.67% |

### Final Training Performance

<div align="center">

| 🟢 Training Accuracy | 🔵 Validation Accuracy |
|:---:|:---:|
| **100%** | **99.67%** |

</div>

The model achieved a final training accuracy of **100%** and a final validation accuracy of **99.67%** during the notebook's 10-epoch training run.

> ⚠️ These are notebook validation results. They do not establish clinical accuracy or performance on unseen external datasets. An independent test dataset and additional evaluation metrics are needed for a more reliable assessment.

---

## 📉 Loss Results

| Epoch | Training Loss | Validation Loss |
|:---:|---:|---:|
| 1 | 0.5295 | 0.3120 |
| 2 | 0.1863 | 0.1198 |
| 3 | 0.1154 | 0.0746 |
| 4 | 0.0442 | 0.0500 |
| 5 | 0.0277 | 0.0219 |
| 6 | 0.0091 | 0.0216 |
| 7 | 0.0025 | 0.0033 |
| 8 | 0.0005 | 0.0065 |
| 9 | 0.0004 | 0.0041 |
| 10 | 0.0001 | 0.0041 |

---

## 💾 Model Saving

The trained model is saved using the HDF5 format.

```python
model.save('/content/drive/MyDrive/BrainTumor_12.h5')
```

### Saved Model

```text
BrainTumor_12.h5
```

The saved model contains the learned CNN weights and architecture and can be loaded for prediction.

---

## 🔄 Loading the Trained Model

```python
from tensorflow.keras.models import load_model

model = load_model(
    '/content/drive/MyDrive/BrainTumor_12.h5'
)

print("Model Loaded")
```

---

## 🔍 Image Prediction

A new MRI image is loaded, resized, normalized, and passed to the trained model.

### Step 1: Load Image

```python
from tensorflow.keras.preprocessing import image
import matplotlib.pyplot as plt

test_image_path = "tumor.jpg"

img = image.load_img(
    test_image_path,
    target_size=(224, 224)
)

plt.imshow(img)
plt.axis('off')
plt.show()
```

### Step 2: Preprocess Image

```python
import numpy as np

img_array = image.img_to_array(img)

img_array = np.expand_dims(
    img_array,
    axis=0
)

img_array /= 255.0
```

### Step 3: Predict

```python
prediction = model.predict(img_array)

print(prediction)
```

### Step 4: Display Classification

```python
if prediction[0][0] >= 0.5:
    print("🔴 You have brain tumor.")
else:
    print("🟢 You do not have brain tumor.")
```

The threshold used in the notebook is `0.5`.

> Confirm that the generator's class mapping assigns `1` to the tumor class and `0` to the no-tumor class before using this interpretation.

---

## 🧪 Example Prediction

The notebook's sample prediction returned:

```text
Prediction: [[1.]]
You have brain tumor.
```

This indicates the model output was approximately `1.0` for the provided sample image and the code assigned it to the tumor class.

---

## 🚀 How to Run the Project

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/brain-tumor-binary-classification-cnn.git
```

### 2️⃣ Navigate to the Project Directory

```bash
cd brain-tumor-binary-classification-cnn
```

### 3️⃣ Install Dependencies

```bash
pip install tensorflow numpy matplotlib jupyter
```

### 4️⃣ Open the Notebook

Open `Day1.ipynb` in:

- Google Colab
- Jupyter Notebook
- JupyterLab

### 5️⃣ Configure Dataset Path

Update the dataset path according to your environment.

Example Google Colab path:

```python
DATASET_PATH = '/content/drive/MyDrive/tumor_data'
```

### 6️⃣ Run the Notebook

Run the notebook cells sequentially to:

- Load the dataset
- Preprocess MRI images
- Build the CNN
- Train the model
- Validate performance
- Save the trained model
- Load the model
- Perform predictions

---

## 🔮 Future Improvements

- 📊 Add confusion matrix visualization
- 📈 Calculate precision, recall, F1-score and ROC-AUC
- 🧪 Evaluate on a completely independent test dataset
- 🔄 Apply data augmentation
- 🧠 Experiment with transfer learning
- 🏗️ Compare CNN with ResNet, VGG and EfficientNet
- 🔍 Implement Grad-CAM for visual explainability
- 🌐 Build a web application for image upload and prediction
- 🚀 Deploy the model using Flask or FastAPI
- 📱 Develop an accessible user interface
- 🛡️ Improve robustness and generalization

---

## ⚠️ Disclaimer

This project is intended **only for educational and research purposes**.

The model is not clinically validated and must not be used for medical diagnosis, treatment decisions, or as a substitute for professional medical evaluation.

A model prediction does not confirm the presence or absence of a brain tumor. Medical decisions should be made by qualified healthcare professionals using appropriate diagnostic procedures.

---

## 👩‍💻 Author

**Harini R**

GitHub: [hariniqo](https://github.com/hariniqo)

---

## 📄 License

This project is licensed under the MIT License, if the MIT license file is included in the repository.

---

<div align="center">

### ⭐ If you find this project useful, consider giving it a star!

**Built with Python, TensorFlow & Deep Learning 💙**

</div>
