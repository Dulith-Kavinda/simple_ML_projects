# Simple Digit Recognizer

A simple yet effective digit recognition system built with TensorFlow and Keras that classifies handwritten digits (0-9) using the MNIST dataset.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Dataset](#dataset)
- [Model Architecture](#model-architecture)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Results](#results)
- [Model Performance](#model-performance)
- [Visualization](#visualization)
- [Future Improvements](#future-improvements)
- [Contributing](#contributing)
- [License](#license)

## 🔍 Overview

This project implements a neural network classifier for handwritten digit recognition using the classic MNIST dataset. The project demonstrates two different model architectures, comparing a simple single-layer network with a more complex multi-layer network to showcase performance improvements.

## ✨ Features

- **Data Preprocessing**: Automatic flattening and normalization of MNIST images
- **Two Model Implementations**:
  - Simple single-layer network (baseline)
  - Improved multi-layer network with hidden layers
- **Model Evaluation**:  Comprehensive accuracy and loss metrics
- **Visualization**: Confusion matrix to analyze prediction patterns
- **Easy to Use**: Simple Jupyter Notebook interface

## 📊 Dataset

The project uses the **MNIST dataset**, which contains: 
- **60,000 training images** of handwritten digits
- **10,000 test images** of handwritten digits
- Image size: **28x28 pixels** (grayscale)
- **10 classes** (digits 0-9)

The dataset is automatically downloaded via TensorFlow/Keras. 

## 🏗️ Model Architecture

### Model 1: Simple Single-Layer Network
```
Input Layer: 784 neurons (28x28 flattened)
Output Layer: 10 neurons (sigmoid activation)
```
- **Optimizer**: Adam
- **Loss Function**: Sparse Categorical Crossentropy
- **Accuracy**: ~92. 6%

### Model 2: Improved Multi-Layer Network
```
Input Layer: 784 neurons (28x28 flattened)
Hidden Layer:  100 neurons (ReLU activation)
Output Layer: 10 neurons (Softmax activation)
```
- **Optimizer**: Adam
- **Loss Function**: Sparse Categorical Crossentropy
- **Accuracy**: ~97.0%

## 🛠️ Requirements

```
tensorflow>=2.0.0
numpy>=1.19.0
pandas>=1.1.0
matplotlib>=3.3.0
seaborn>=0.11.0
jupyter>=1.0.0
```

## 📥 Installation

1. **Clone the repository**:
```bash
git clone https://github.com/Dulith-Kavinda/simple_digit_recognizer. git
cd simple_digit_recognizer
```

2. **Create a virtual environment** (optional but recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install required packages**:
```bash
pip install tensorflow numpy pandas matplotlib seaborn jupyter
```

## 🚀 Usage

1. **Start Jupyter Notebook**:
```bash
jupyter notebook
```

2. **Open the notebook**:
   - Navigate to `simple_digit_recognizer. ipynb`

3. **Run the cells sequentially**:
   - Load and explore the data
   - Preprocess the images (flatten and normalize)
   - Train Model 1 (simple network)
   - Evaluate Model 1
   - Train Model 2 (improved network)
   - Evaluate Model 2
   - Generate confusion matrix

## 📈 Results

### Model Performance Comparison

| Model | Architecture | Accuracy | Loss |
|-------|-------------|----------|------|
| Model 1 | Single Layer (10 neurons) | 92.6% | 0.2666 |
| Model 2 | Multi-Layer (100+10 neurons) | 97.0% | 0.0956 |

### Key Findings

- Adding a hidden layer with ReLU activation significantly improves performance
- The improved model achieves **~4. 4% better accuracy**
- Training time increases only marginally with the additional layer
- The model converges within 5 epochs

## 📊 Visualization

The project includes: 

1. **Sample Digit Visualization**: Display of test images with their actual labels
2. **Prediction Probabilities**: Raw model output showing confidence scores
3. **Confusion Matrix**:  Heatmap showing correct and incorrect predictions
   - Blue boxes indicate correct predictions
   - Other colored boxes show misclassifications

## 🔄 Data Preprocessing

The notebook implements the following preprocessing steps: 

1. **Flattening**: Convert 28x28 images to 784-dimensional vectors
   ```python
   x_train_flattern = x_train.reshape(len(x_train), 28*28)
   ```

2. **Normalization**: Scale pixel values from [0, 255] to [0, 1]
   ```python
   x_train_flattern = x_train_flattern / 255.0
   ```

## 🚀 Future Improvements

Potential enhancements to consider:

- [ ] Implement Convolutional Neural Networks (CNNs) for better accuracy
- [ ] Add dropout layers to prevent overfitting
- [ ] Implement data augmentation
- [ ] Add early stopping and model checkpointing
- [ ] Create a web interface for real-time digit recognition
- [ ] Deploy the model using TensorFlow Lite for mobile devices
- [ ] Add support for custom handwritten digit input
- [ ] Implement ensemble methods
- [ ] Add learning rate scheduling
- [ ] Export model for production use

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/improvement`)
3. Make your changes
4. Commit your changes (`git commit -am 'Add new feature'`)
5. Push to the branch (`git push origin feature/improvement`)
6. Create a Pull Request

## 📝 Notes

- The notebook uses TensorFlow/Keras for model building and training
- Training is performed for 5 epochs (adjustable)
- The confusion matrix helps identify which digits are most commonly misclassified
- Model evaluation uses the separate test set to ensure unbiased results

## 🙏 Acknowledgments

- **MNIST Database**:  Yann LeCun, Corinna Cortes, and Christopher J. C. Burges
- **TensorFlow/Keras**: For providing excellent deep learning frameworks
- **Python Community**: For the amazing data science libraries

## 📧 Contact

For questions or suggestions, please open an issue on GitHub or contact the repository owner.

---

**Project Status**: Active Development

**Last Updated**: January 2026
