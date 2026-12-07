# 🐶 CNN-Based Dog vs. Cat Image Classification

## 📌 Project Overview

This project implements a Convolutional Neural Network (CNN) to classify images into two categories: Dogs and Cats.

The model uses deep learning techniques to automatically extract image features and identify whether an input image belongs to the Dog or Cat category.

The implementation is developed using TensorFlow and Keras with the Cats vs Dogs dataset from TensorFlow Datasets.

## 🎯 Objectives

- Understand Convolutional Neural Networks (CNN).
- Perform image classification using deep learning.
- Automatically extract features from images.
- Build and train a CNN model using TensorFlow/Keras.
- Evaluate model performance using classification metrics.
- Visualize training accuracy, loss, and confusion matrix.
- Predict whether a new image contains a dog or a cat.

## 🛠️ Technologies Used

- Python
- Google Colab
- TensorFlow
- Keras
- TensorFlow Datasets
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 📂 Dataset Description

**Dataset:** Cats vs Dogs

The dataset contains images of cats and dogs used for binary image classification.

### Dataset Details

| Attribute | Description |
|---|---|
| Dataset Name | Cats vs Dogs |
| Dataset Source | TensorFlow Datasets |
| Total Images | Approximately 23,000 |
| Number of Classes | 2 |
| Class 1 | Cat |
| Class 2 | Dog |
| Image Size | 128 × 128 |
| Color Channels | RGB |
| Training Data | 80% |
| Testing Data | 20% |

The dataset is automatically downloaded using TensorFlow Datasets.

## 🧠 CNN Model Architecture

The CNN model consists of convolutional layers, pooling layers, and fully connected layers.

### Architecture

| Layer | Configuration | Activation |
|---|---|---|
| Input Layer | 128 × 128 × 3 | - |
| Conv2D | 32 Filters | ReLU |
| MaxPooling2D | 2 × 2 | - |
| Conv2D | 64 Filters | ReLU |
| MaxPooling2D | 2 × 2 | - |
| Conv2D | 128 Filters | ReLU |
| MaxPooling2D | 2 × 2 | - |
| Flatten | - | - |
| Dense | 128 Neurons | ReLU |
| Dropout | 0.5 | - |
| Output Layer | 1 Neuron | Sigmoid |

### Model Configuration

- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Evaluation Metric: Accuracy
- Epochs: 10
- Batch Size: 32
- Image Dimensions: 128 × 128

## ⚙️ Project Workflow

1. Import the required Python libraries.
2. Download the Cats vs Dogs dataset.
3. Preprocess and resize images.
4. Normalize pixel values between 0 and 1.
5. Split the dataset into training and testing sets.
6. Visualize sample dog and cat images.
7. Build the CNN architecture.
8. Compile the model using Adam optimizer.
9. Train the model using training images.
10. Evaluate the model using testing images.
11. Generate classification reports.
12. Visualize the confusion matrix.
13. Plot training and validation accuracy and loss.
14. Save the trained CNN model.
15. Predict new dog and cat images.

## 📊 Model Evaluation

The model performance is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Training Accuracy
- Validation Accuracy
- Training Loss
- Validation Loss

## 📈 Results

The trained CNN model learns visual features such as shapes, textures, and patterns to distinguish between dogs and cats.

The project generates the following outputs:

- Sample Dataset Visualization
- CNN Model Summary
- Training and Validation Accuracy Graph
- Training and Validation Loss Graph
- Confusion Matrix
- Classification Report
- Dog vs Cat Image Predictions

The actual classification accuracy depends on the training process and dataset.

## 🚀 How to Run the Project

**Step 1:** Open Google Colab.

https://colab.research.google.com/

**Step 2:** Create a new notebook.

**Step 3:** Copy and paste the project code into a code cell.

**Step 4:** Run the code.

**Step 5:** Wait for the dataset to download and the model to train.

**Step 6:** View the evaluation metrics, graphs, and predictions.

### Google Colab GPU (Optional)

For faster training:

1. Open Runtime.
2. Select Change runtime type.
3. Choose T4 GPU if available.
4. Save and execute the notebook.

## 💾 Model Saving

The trained model is saved in Keras format:

```text
dog_cat_cnn_model.keras
```

This model can be reused for future image classification without training from scratch.

## 📁 Project Structure

```text
CNN-Dog-Cat-Classification/
│
├── CNN_Dog_Cat_Classification.ipynb
│
├── dog_cat_cnn_model.keras
│
└── README.md
```

## 🔮 Future Improvements

- Improve classification accuracy using data augmentation.
- Implement transfer learning using MobileNetV2 or VGG16.
- Increase the number of training epochs.
- Experiment with different CNN architectures.
- Develop a web application for uploading and classifying images.
- Deploy the trained model using Flask or Streamlit.

## 👨‍💻 Author

**Keerthivasan M**

GitHub: https://github.com/keerthivasan417

## 📜 License

This project is developed for educational and learning purposes.
