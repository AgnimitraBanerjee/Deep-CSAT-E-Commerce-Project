# 🧠 Customer Satisfaction Prediction (Deep Learning)
## 📋 Overview

This project predicts Customer Satisfaction (CSAT) scores using Artificial Neural Networks (ANN) on 85,907 e-commerce customer service records (20 variables). It delivers real-time insights to enhance service quality and business decisions.

## 🧾 Data Preparation

Handled missing values (Customer_city, Product_category, Item_price)

Encoded categorical variables

Applied SMOTE to balance classes

## 🔍 Key Insights

⏱️ Faster responses (<2 hrs) → higher CSAT

🛍️ Certain product categories → lower satisfaction

👨‍💼 Experienced agents → better CSAT

🕒 Shift imbalance affected satisfaction

💰 Higher prices → higher expectations, lower CSAT

## 🧠 Model Summary

Model: ANN (70:30 split)

Training Accuracy: 74.9%

Testing Accuracy: 72.5%

Precision: up to 87%

Recall: up to 97%

F1-score (macro avg): ~0.74

## 💡 Insights & Conclusion

The ANN model effectively predicts highly satisfied and dissatisfied customers but struggles with mid-range CSAT. Results show deep learning can reliably forecast satisfaction and identify key improvement areas in response time, product handling, and agent training.

## 🧰 Tech Stack

Python, TensorFlow, Keras, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, Imbalanced-learn
