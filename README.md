# 🔢 Handwritten Digit Recognizer using CNN

## 📌 Project Overview

This project is a Deep Learning-based Handwritten Digit Recognition system that uses a **Convolutional Neural Network (CNN)** to recognize handwritten digits from **0 to 9**.

The model is trained using the **MNIST dataset**, which contains thousands of handwritten digit images.

The trained CNN analyzes an input image and predicts which digit it represents.

---

## 🎯 Objective

The main objective of this project is to develop a deep learning model that can accurately recognize handwritten digits using image processing and Convolutional Neural Networks.

The system can identify digits from **0 to 9** based on their handwritten image patterns.

---

## 🛠️ Technologies Used

* **Python**
* **TensorFlow**
* **Keras**
* **NumPy**
* **Matplotlib**
* **Scikit-learn**
* **Seaborn**
* **Google Colab**
* **Convolutional Neural Network (CNN)**

---

## 📊 Dataset — MNIST

The project uses the **MNIST handwritten digit dataset**.

The dataset contains grayscale images of handwritten digits from 0 to 9.

### Dataset Details

| Feature           | Description                  |
| ----------------- | ---------------------------- |
| Training Images   | 60,000                       |
| Testing Images    | 10,000                       |
| Image Size        | 28 × 28 pixels               |
| Image Type        | Grayscale                    |
| Number of Classes | 10                           |
| Classes           | 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 |

---

## 🧠 Deep Learning Algorithm

### Convolutional Neural Network (CNN)

A CNN is a deep learning algorithm commonly used for image classification and computer vision tasks.

In this project, the CNN learns visual patterns from handwritten digit images and uses these patterns to classify the digits.

### CNN Architecture

```text
Input Image
28 × 28 × 1
     ↓
Convolutional Layer
32 Filters
     ↓
Max Pooling
     ↓
Convolutional Layer
64 Filters
     ↓
Max Pooling
     ↓
Flatten
     ↓
Dense Layer
128 Neurons
     ↓
Dropout
     ↓
Output Layer
10 Classes
     ↓
Predicted Digit
```

---

## ⚙️ Project Workflow

```text
MNIST Dataset
      ↓
Load Dataset
      ↓
Explore Images
      ↓
Normalize Pixel Values
      ↓
Reshape Images
      ↓
Build CNN Model
      ↓
Compile Model
      ↓
Train Model
      ↓
Evaluate Model
      ↓
Predict Digits
      ↓
Confusion Matrix
      ↓
Classification Report
```

---

## 🔄 Implementation Steps

### 1. Load Dataset

The MNIST dataset is loaded using TensorFlow/Keras.

The dataset is divided into training and testing sets.

### 2. Data Preprocessing

Pixel values originally range from 0 to 255.

They are normalized to the range:

```text
0 to 1
```

The images are also reshaped to the format required by the CNN.

### 3. Build CNN Model

The model contains convolutional layers, pooling layers, dense layers, and a dropout layer.

### 4. Train the Model

The CNN is trained using the training images and their corresponding digit labels.

### 5. Evaluate the Model

The trained model is evaluated using the testing dataset.

### 6. Make Predictions

The model predicts the digit represented by previously unseen handwritten images.

---

## 📈 Model Performance

The CNN model typically achieves approximately **98–99% test accuracy** on the MNIST dataset.

### Evaluation Metrics

The model is evaluated using:

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix
* Training and Validation Accuracy
* Training and Validation Loss

> **Note:** Replace the accuracy above with your actual test accuracy from Google Colab for the final version of this README.

---

## 📊 Training and Validation Accuracy

During training, the model's training and validation accuracy are monitored across multiple epochs.

The accuracy graph helps determine how well the model learns from the training data.

---

## 📉 Training and Validation Loss

The loss graph shows how the model's prediction error changes during training.

A decreasing loss generally indicates that the model is learning effectively.

---

## 🔢 Digit Prediction

The trained model can predict handwritten digits from the test dataset.

Example:

```text
Input Image
     ↓
CNN Model
     ↓
Prediction
     ↓
Digit: 7
```

The project also displays predicted and actual labels for sample test images.

---

## 🔲 Confusion Matrix

The confusion matrix shows how accurately the CNN classifies each digit from 0 to 9.

It helps identify which digits are correctly classified and which digits are sometimes confused with one another.

For example:

```text
Actual Digit → Predicted Digit
```

A high number along the diagonal indicates correct predictions.

---

## 📋 Classification Report

The classification report provides:

* Precision
* Recall
* F1-score
* Support

for each digit class from **0 to 9**.

---

## 📂 Project Structure

```text
Handwritten-Digit-Recognizer-CNN/
│
├── Handwritten_Digit_Recognizer_CNN.ipynb
│
├── handwritten_digit_recognizer.keras
│
├── requirements.txt
│
└── README.md
```

### File Description

| File                                     | Description                            |
| ---------------------------------------- | -------------------------------------- |
| `Handwritten_Digit_Recognizer_CNN.ipynb` | Complete Google Colab/Jupyter Notebook |
| `handwritten_digit_recognizer.keras`     | Trained CNN model                      |
| `requirements.txt`                       | Required Python libraries              |
| `README.md`                              | Project documentation                  |

---

## ▶️ How to Run the Project

### Using Google Colab

1. Open the `.ipynb` notebook.
2. Open it using Google Colab.
3. Run the cells from top to bottom.
4. Load the MNIST dataset.
5. Preprocess the images.
6. Build the CNN model.
7. Train the model.
8. Evaluate the model.
9. Generate predictions.

### Using a Local Computer

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/Handwritten-Digit-Recognizer-CNN.git
```

Go into the project directory:

```bash
cd Handwritten-Digit-Recognizer-CNN
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook
```

Run the notebook cells sequentially.

---

## 🚀 Future Improvements

The project can be improved by:

* Creating a web-based digit drawing interface.
* Adding real-time digit recognition.
* Deploying the CNN model as a web application.
* Developing an Android application.
* Using data augmentation to improve robustness.
* Supporting handwritten characters beyond digits.
* Deploying the model using cloud services.

---

## 🌍 Applications

Handwritten digit recognition can be used in:

* Digitizing handwritten documents
* Postal code recognition
* Bank cheque processing
* Form processing
* Number plate/document analysis
* Educational applications
* Optical Character Recognition (OCR) systems

---

## 📚 Learning Outcomes

Through this project, I learned:

* Deep Learning fundamentals
* Convolutional Neural Networks
* Image preprocessing
* MNIST dataset handling
* Model training and evaluation
* Accuracy and loss analysis
* Confusion matrix analysis
* Classification reports
* TensorFlow and Keras
* Saving trained deep learning models
* Using GitHub for project documentation

---

## 👨‍💻 Author

**B.Aakash**

Artificial Intelligence & Data Science

---

## 📜 License

This project is created for educational and internship purposes.
