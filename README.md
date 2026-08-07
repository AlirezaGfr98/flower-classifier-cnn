# 🌸 Flower Species Classifier

A deep learning image classifier that identifies 17 different flower species using Transfer Learning with MobileNetV2. Built with TensorFlow/Keras, featuring data augmentation, fine-tuning, and real image prediction.

## 📊 Dataset
- **Classes:** 17 flower species
- **Training images:** 1190
- **Test images:** 170
- **Image size:** 224x224 pixels

## 🏗️ Model Architecture
- **Base Model:** MobileNetV2 (pre-trained on ImageNet)
- **Custom Layers:** GlobalAveragePooling2D → Dense(512, ReLU) → Dropout(0.5) → Dense(17, Softmax)
- **Techniques:** Data augmentation, Transfer learning, Fine-tuning, Early stopping

## 📈 Results
- **Test Accuracy:** ~84%
- **Fine-tuned Accuracy:** ~82%

## 🚀 Features
- Data augmentation (rotation, zoom, shift, flip)
- Transfer learning with MobileNetV2
- Fine-tuning of top layers
- Early stopping to prevent overfitting
- Individual image prediction

## 🛠️ Requirements
- Python 3.7+
- TensorFlow 2.x
- NumPy
- Matplotlib
- Pillow

## 📁 Project Structure