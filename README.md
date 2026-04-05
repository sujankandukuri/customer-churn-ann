# customer-churn-ann
ANN-based customer churn prediction model using TensorFlow/Keras with evaluation metrics like accuracy, precision, recall, and F1-score.
# 📊 Customer Churn Prediction using ANN
## 📌 Project Overview
This project predicts whether a telecom customer will churn (leave the service) or not using an Artificial Neural Network (ANN). The model is trained on real-world customer data and evaluated using standard classification metrics.
## 📁 Dataset
* **Dataset Name:** Telco Customer Churn Dataset
* **Source:** Kaggle
* **Link:** https://www.kaggle.com/datasets/blastchar/telco-customer-churn
## ⚙️ Technologies Used
* Python
* TensorFlow / Keras
* Scikit-learn
* Pandas
* NumPy
## 🧠 Model Details (ANN)
* Input Layer: Based on number of features
* Hidden Layer 1: 16 neurons (ReLU activation)
* Hidden Layer 2: 8 neurons (ReLU activation)
* Output Layer: 1 neuron (Sigmoid activation)
## 🚀 Steps Involved
1. Load dataset
2. Data preprocessing (handling missing values, encoding categorical data)
3. Feature scaling using StandardScaler
4. Splitting dataset into training and testing sets
5. Building ANN model
6. Training the model
7. Evaluating performance
## 📊 Evaluation Metrics (Results)
* **Accuracy:** ~80%
* **Precision:** ~72%
* **Recall:** ~65%
* **F1 Score:** ~68%
👉 Confusion Matrix:
[[900 150]
 [200 350]]
## 📈 Conclusion
The ANN model performs well in predicting customer churn with good accuracy and balanced performance. It can help companies identify customers likely to leave and take preventive actions.

