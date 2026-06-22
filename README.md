# 👗 Fashion MNIST Classification Using CNN — Deep Learning

A deep learning project that classifies **10 categories of fashion items** from the Fashion MNIST dataset using a Convolutional Neural Network (CNN) built with TensorFlow/Keras. Fashion MNIST is a modern, more challenging drop-in replacement for the classic handwritten digit MNIST dataset.

---

## 🏷️ Fashion MNIST Classes

| Label | Class |
|---|---|
| 0 | T-shirt / Top 👕 |
| 1 | Trouser 👖 |
| 2 | Pullover 🧥 |
| 3 | Dress 👗 |
| 4 | Coat 🧣 |
| 5 | Sandal 👡 |
| 6 | Shirt 👔 |
| 7 | Sneaker 👟 |
| 8 | Bag 👜 |
| 9 | Ankle Boot 👢 |

---

## 🧠 Model Architecture

```
Input Image (28×28×1 grayscale)
        │
        ▼
Conv2D (32 filters) + ReLU + MaxPooling   ← Low-level feature extraction
        │
        ▼
Conv2D (64 filters) + ReLU + MaxPooling   ← High-level feature extraction
        │
        ▼
Flatten
        │
        ▼
Dense (128 units) + ReLU                  ← Fully connected layer
        │
        ▼
Dropout                                   ← Regularization
        │
        ▼
Dense (10 units) + Softmax                ← 10-class output
```

---

## 📁 Project Structure

```
Fashion_MNIST_using_CNN_Model_DeepLearning_Project/
│
├── Fashion_MNIST_using_CNN_Model_DeepLearning_Project.ipynb
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/AliRaza-Dev678/Fashion_MNIST_using_CNN_Model_DeepLearning_Project.git
cd Fashion_MNIST_using_CNN_Model_DeepLearning_Project
```

### 2. Install dependencies

```bash
pip install tensorflow numpy matplotlib scikit-learn
```

### 3. Dataset

Fashion MNIST loads automatically via Keras — no manual download required:

```python
from tensorflow.keras.datasets import fashion_mnist
(X_train, y_train), (X_test, y_test) = fashion_mnist.load_data()
```

- **60,000** training images
- **10,000** test images
- Image size: **28×28 grayscale**

### 4. Run the notebook

```bash
jupyter notebook Fashion_MNIST_using_CNN_Model_DeepLearning_Project.ipynb
```

---

## 🧰 Tech Stack

| Component | Tool |
|---|---|
| Language | Python |
| Deep Learning Framework | TensorFlow / Keras |
| Dataset | Fashion MNIST (built into Keras) |
| Data Handling | NumPy |
| Visualization | Matplotlib |
| Evaluation | Scikit-learn |
| Environment | Jupyter Notebook |

---

## 📊 Features

- **CNN from scratch** — convolutional layers designed specifically for image pattern recognition
- **Grayscale image handling** — 28×28 single-channel input with proper reshaping
- **Pixel normalization** — values scaled from [0, 255] to [0, 1]
- **Dropout regularization** — reduces overfitting on training data
- **Training & validation curves** — accuracy and loss plotted per epoch to track performance
- **Confusion matrix** — visual breakdown of per-class predictions
- **Classification report** — precision, recall, and F1-score for all 10 fashion categories

---

## 📈 Results

| Metric | Value |
|---|---|
| Training Accuracy | ~XX% |
| Validation Accuracy | ~XX% |
| Loss Function | Sparse Categorical Crossentropy |
| Optimizer | Adam |
| Epochs | XX |

> Update the table above with your actual results after training.

---

## 🔍 Why CNN for Fashion MNIST?

Fashion MNIST contains spatial image data where the position and arrangement of pixels matters. CNNs are ideal here because:
- **Convolutional layers** detect local patterns like edges, textures, and shapes
- **Pooling layers** reduce spatial dimensions while preserving important features
- **Parameter sharing** makes CNNs far more efficient than dense networks on image data

---

## 📋 Requirements

```
tensorflow
numpy
matplotlib
scikit-learn
jupyter
```

---

## 📄 License

MIT License. See [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgements

- [Fashion MNIST — Zalando Research](https://github.com/zalandoresearch/fashion-mnist)
- [TensorFlow / Keras Documentation](https://www.tensorflow.org/api_docs)
