# 🐱🐶 Cat & Dog Detection

A deep learning project for classifying images of cats and dogs using Convolutional Neural Networks (CNNs) built with TensorFlow and Keras.

## 📌 Project Overview

This project trains a binary image classification model capable of distinguishing between cats and dogs from input images. The model learns visual features such as shape, texture, ears, eyes, and fur patterns to make accurate predictions.

The repository includes:

* Data preprocessing
* Model training
* Model evaluation
* Prediction on custom images
* Visualization of training performance

## 🚀 Features

* Binary image classification (Cat vs Dog)
* Image preprocessing and normalization
* CNN-based architecture
* Training and validation monitoring
* Prediction on new images
* TensorFlow/Keras implementation

## 📂 Project Structure

```text
Cat_Dog_Detection/
│
├── dataset/                 # Dataset files
├── models/                  # Saved trained models
├── notebooks/               # Jupyter notebooks
├── images/                  # Sample images
├── train.py                 # Training script
├── predict.py               # Prediction script
├── requirements.txt         # Dependencies
└── README.md
```

## 📊 Dataset

The project uses image data containing cats and dogs for binary classification.

Dataset source:

* Kaggle Dataset: https://www.kaggle.com/datasets/sachinshrivastv/simple-mnist

> Note: The dataset should be downloaded manually and placed inside the appropriate dataset directory before training.

## 🛠 Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* Matplotlib
* OpenCV
* Jupyter Notebook

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/TatevKeshish-Ghukasyan/Cat_Dog_Detection.git
cd Cat_Dog_Detection
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## 🏋️ Training

Run the training script:

```bash
python train.py
```

The model will:

1. Load and preprocess images
2. Split data into training and validation sets
3. Train the CNN model
4. Save the trained model

## 🔍 Prediction

To classify a new image:

```bash
python predict.py --image path/to/image.jpg
```

Example output:

```text
Prediction: Dog
Confidence: 97.8%
```

or

```text
Prediction: Cat
Confidence: 95.4%
```

## 📈 Model Evaluation

The model performance is evaluated using:

* Accuracy
* Loss
* Validation Accuracy
* Validation Loss

Training curves can be visualized to monitor learning progress and detect overfitting.

## 🧠 Model Architecture

The network consists of:

* Convolutional Layers
* Max Pooling Layers
* Dropout Layers
* Fully Connected Dense Layers
* Sigmoid Output Layer

This architecture is designed for binary image classification tasks.

## 📷 Example Predictions

| Image     | Prediction |
| --------- | ---------- |
| Cat Image | Cat        |
| Dog Image | Dog        |

## 🔮 Future Improvements

* Transfer Learning (MobileNetV2, ResNet50)
* Data Augmentation
* Hyperparameter Optimization
* Deployment as a Web Application
* Real-time Detection using Webcam

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a new branch
3. Make improvements
4. Submit a pull request

## 📄 License

This project is intended for educational and research purposes.

## 👩‍💻 Author

**Tatev Keshish-Ghukasyan**

GitHub Repository:
https://github.com/TatevKeshish-Ghukasyan/Cat_Dog_Detection
