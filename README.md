# Handwritten Digit Recognition (MNIST)

An implementation of a multilayer neural network using **Keras** (accuracy ~98.3%) and **TensorFlow** (accuracy >99%) for classifying handwritten digits from the MNIST dataset.  

---

## 📌 About MNIST Dataset
The **MNIST database** (Modified National Institute of Standards and Technology) of handwritten digits consists of:
- **60,000 training images**
- **10,000 test images**  

Each image is **28x28 pixels**, grayscale, and centered.  

---

## 🧠 Model Architecture
The neural network uses a **feedforward architecture**:
- **Input Layer**: 784 nodes (28x28 pixels flattened)  
- **Hidden Layers**: Fully connected dense layers with ReLU activation  
- **Output Layer**: 10 nodes (digits 0–9) with softmax activation  

This is known as a *feedforward neural network* because data flows only from inputs → hidden layers → outputs (no feedback loops).  

![Neural Network](http://i.imgur.com/HdfentB.png)

---

## 📊 Model Summary
Sequential CNN model built with Keras/TensorFlow:

![Summary](assets/model/model_summary.png)

---

## 🚀 Getting Started

### Clone the Repository
```bash
git clone https://github.com/SIJNKHADKA/handwritten-digit-recognition.git
cd handwritten-digit-recognition
