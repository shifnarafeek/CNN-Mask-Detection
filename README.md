# 😷 CNN-Based Face Mask Detection

A Deep Learning project that uses a **Convolutional Neural Network (CNN)** to classify face images into two categories:

- 😷 With Mask
- ❌ Without Mask

This project demonstrates the application of Deep Learning and Computer Vision for image classification using Python and TensorFlow/Keras.

## 🎯 Project Objectives

- Develop a CNN model for face mask classification.
- Preprocess and analyze image datasets.
- Apply L1 and L2 regularization concepts.
- Train and evaluate a Deep Learning model.
- Predict mask status from uploaded images.

## 🛠️ Technologies Used

- Python
- TensorFlow and Keras
- Convolutional Neural Network (CNN)
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

## 📂 Dataset

**Dataset:** Face Mask Detection Dataset

**Source:** [Kaggle – Face Mask Detection](https://www.kaggle.com/datasets/debarghamitraroy/face-mask-detection)

The dataset contains two categories:

- `with_mask`
- `without_mask`

Images are resized to **48 × 48 pixels** before being used for model training.

## ⚙️ Project Workflow

1. Download the dataset from Kaggle.
2. Load and explore images.
3. Preprocess images using OpenCV.
4. Resize images to 48 × 48 pixels.
5. Normalize pixel values between 0 and 1.
6. Assign labels to the images.
7. Split the dataset into training and testing sets.
8. Build a CNN architecture.
9. Apply L2 regularization and dropout.
10. Train the model for 20 epochs.
11. Evaluate model performance.
12. Upload a new image and predict mask status.

## 🧠 CNN Model Architecture

The CNN model consists of:

- Input Layer – 48 × 48 × 3
- Convolutional Layer – 64 filters
- Max Pooling Layer
- Convolutional Layer – 128 filters
- Max Pooling Layer
- Flatten Layer
- Dense Layer – 64 neurons
- Dropout – 0.4
- Dense Layer – 32 neurons
- Dropout – 0.4
- Output Layer – 2 classes

**Regularization:** L2 regularization is applied to dense layers to help reduce overfitting.

The project also includes a theoretical explanation of L1 and L2 regularization.

## 📊 Model Evaluation

The model performance is evaluated using:

- Accuracy
- Loss
- Precision
- Recall
- F1-score
- Classification Report

*Final accuracy and evaluation results will be updated after running the completed model.*

## 🚀 How to Run the Project

**Step 1: Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/CNN-Mask-Detection.git
```

**Step 2: Open Google Colab**

https://colab.research.google.com/

**Step 3:** Upload the notebook file.

**Step 4:** Install the required libraries and configure Kaggle dataset access.

**Step 5:** Run all notebook cells.

**Step 6:** Upload a new face image to test the prediction.

## 📁 Project Structure

```text
CNN-Mask-Detection/
│
├── face_mask_detection.ipynb
├── README.md
├── requirements.txt
│
├── images/
│   ├── accuracy_graph.png
│   ├── loss_graph.png
│   └── prediction_result.png
│
└── model/
    └── face_mask_detection_cnn.keras
```

*The images and model folders are optional. Add them after generating the corresponding files.*

## 🔮 Future Improvements

- Improve model performance using more diverse datasets.
- Integrate real-time face mask detection using a webcam.
- Implement face detection before mask classification.
- Deploy the model using Flask or Streamlit.
- Explore transfer learning techniques such as MobileNetV2.

## 👩‍💻 Author

**Shifna Rafeek**

BCA Graduate | Aspiring Data Scientist

---

⭐ If you find this project interesting, feel free to star the repository!
