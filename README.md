# 🍎 FruitClassifier

A deep learning image classification project that identifies different types of fruits from images using a Convolutional Neural Network (CNN). This project demonstrates the complete machine learning workflow, including data preprocessing, model training, evaluation, and inference.

## 📌 Project Overview

The goal of this project is to build an image classifier capable of recognizing fruit categories from input images. The model is trained using TensorFlow/Keras and can predict the fruit shown in a given image.

This project was developed as part of a machine learning course to demonstrate practical experience with computer vision and deep learning.

---

## 🚀 Features

- Image preprocessing and normalization
- Convolutional Neural Network (CNN) for classification
- Model training and validation
- Accuracy and loss visualization
- Predict fruit classes from new images
- Export trained model for future inference

---

## 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- OpenCV (if used)
- Jupyter Notebook

---

## 📂 Project Structure

```
FruitClassifier/
│
├── dataset/                # Training and testing images
├── models/                 # Saved trained models
├── notebooks/              # Jupyter notebooks
├── images/                 # Sample images
├── train.py                # Model training script
├── predict.py              # Image prediction script
├── requirements.txt        # Project dependencies
└── README.md
```

*(Folder names may vary depending on your implementation.)*

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/dingma0318-max/FruitClassifier.git
```

Navigate into the project directory:

```bash
cd FruitClassifier
```

Install the required packages:

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Project

Train the model:

```bash
python train.py
```

Predict a new image:

```bash
python predict.py
```

Or run the Jupyter notebook if your project is notebook-based:

```bash
jupyter notebook
```

---

## 📊 Model Performance

The model is evaluated using:

- Training Accuracy
- Validation Accuracy
- Training Loss
- Validation Loss

Performance graphs are generated during training to visualize the learning process.

---

## 🧠 How It Works

1. Load and preprocess image data.
2. Resize and normalize images.
3. Train a CNN on labeled fruit images.
4. Evaluate the trained model.
5. Predict the class of unseen fruit images.

---

## 📸 Example Prediction

| Input Image | Prediction |
|-------------|------------|
| Apple Image | 🍎 Apple |
| Banana Image | 🍌 Banana |
| Orange Image | 🍊 Orange |

*(Replace with screenshots from your project if available.)*

---

## 📚 Skills Demonstrated

- Image Classification
- Deep Learning
- Computer Vision
- TensorFlow/Keras
- Data Preprocessing
- Model Evaluation
- Python Programming

---

## 📈 Future Improvements

- Increase dataset size
- Apply data augmentation
- Use transfer learning (MobileNet, ResNet, EfficientNet)
- Deploy as a web application using Flask or Streamlit
- Convert the model to TensorFlow Lite for mobile deployment

---

## 👤 Author

**Martin Ma**

GitHub: https://github.com/dingma0318-max

---

## 📄 License

This project is intended for educational purposes.
