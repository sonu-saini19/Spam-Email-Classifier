# Spam-Email-Classifier
Spam Email Classifier

A machine learning project that classifies emails as Spam or Not Spam (Ham) using Natural Language Processing (NLP) and supervised learning algorithms.

📌 Project Overview

Preprocesses email text (tokenization, stopword removal, stemming).

Converts text into numerical vectors using TF-IDF.

Trains machine learning models (Naive Bayes, Logistic Regression, SVM).

Evaluates performance using accuracy, precision, recall, and F1-score.


⚙ Tech Stack

Python

Scikit-learn

NLTK

Pandas, NumPy

Matplotlib / Seaborn (for visualization)


🚀 Features

Detects spam emails with high accuracy.

Clean and reproducible workflow.

Easy to extend with deep learning (LSTMs, Transformers).


📂 Project Structure

Spam-Email-Classifier/
│── data/                 # Dataset (emails)
│── notebooks/            # Jupyter notebooks for EDA and model training
│── src/                  # Source code (data processing, training, evaluation)
│── models/               # Saved trained models
│── requirements.txt      # Dependencies
│── README.md             # Project description

📊 Model Performance

Accuracy: ~95% (varies by dataset)

Precision (Spam): 0.97

Recall (Spam): 0.94


🔮 Future Improvements

Add deep learning models (BiLSTM / BERT).

Deploy using Streamlit or Flask.

Create an API for real-time email classification.


🙌 Acknowledgements

Dataset: UCI SMS Spam Collection

Libraries: scikit-learn, nltk
