# Customer Feedback Classification using Machine Learning

## 📌 Project Overview

This project classifies customer feedback into predefined categories using **Natural Language Processing (NLP)** and **Machine Learning**. The model is trained on customer feedback text and predicts the appropriate category for new feedback.

The project uses **CountVectorizer** for text feature extraction and **Multinomial Naive Bayes** for classification.

---

## 🚀 Features

* Load and preprocess customer feedback data
* Convert text into numerical features using CountVectorizer
* Train a Multinomial Naive Bayes classifier
* Predict categories for new customer feedback
* Evaluate model performance using Accuracy and Classification Report
* Visualize category distribution with a bar chart

---

## 🛠️ Technologies Used

* Python
* Pandas
* Scikit-learn
* Matplotlib

---

## 📂 Project Structure

```
├── ML_Task_4.ipynb
├── customer_feedback.csv
└── README.md
```

---

## 📊 Machine Learning Workflow

1. Import required libraries
2. Load customer feedback dataset
3. Explore dataset information
4. Split data into training and testing sets
5. Convert text using CountVectorizer
6. Train Multinomial Naive Bayes model
7. Predict customer feedback categories
8. Evaluate model accuracy
9. Generate classification report
10. Visualize category distribution

---

## 📈 Model Used

* **Feature Extraction:** CountVectorizer
* **Classifier:** Multinomial Naive Bayes

---

## 📋 Evaluation Metrics

The model is evaluated using:

* Accuracy Score
* Precision
* Recall
* F1-Score
* Classification Report

---

## 💬 Example Prediction

**Input:**

```
App is slow every time I try.
```

**Predicted Category:**

```
Technical Support
```

*(The predicted category depends on the dataset used for training.)*

---

## 📊 Visualization

The project includes a **bar chart** showing the number of customer feedback entries in each category.

<img width="695" height="553" alt="image" src="https://github.com/user-attachments/assets/fcb1c9e3-1af2-4364-8baa-bd3bc0c4293b" />


---



## 📌 Future Enhancements

* Apply text preprocessing (stopword removal, stemming, lemmatization)
* Use TF-IDF Vectorizer
* Experiment with advanced classifiers (SVM, Logistic Regression)
* Deploy the model as a web application using Flask or Streamlit
* Improve prediction accuracy with larger datasets

---

## 👩‍💻 Author

**Anupriya V**

BCA Student | Aspiring Software Developer | Machine Learning Enthusiast
