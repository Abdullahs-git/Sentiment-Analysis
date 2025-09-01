# 📝 Sentiment Analysis using Bernoulli Naive Bayes

This project implements a **Sentiment Analysis system** in Python, combining **data preprocessing, feature engineering, and machine learning** to classify text into sentiments (positive, negative, neutral, etc.).

---

## 🚀 Key Features

- 📂 **Dataset Exploration** → Shape, unique sentiment classes, and distribution analysis
- 🧹 **Text Cleaning Pipeline**
  - Removes URLs & punctuation
  - Expands contractions (e.g., "can't" → "cannot")
  - Converts text to lowercase
- ✂️ **Feature Engineering** → TF-IDF vectorization (binary mode)
- 🤖 **Model Training** → Bernoulli Naive Bayes
- 📊 **Evaluation Metrics** → Accuracy, Precision, Recall, F1-score, Confusion Matrix, Classification Report
- 🧪 **Real-world Testing** → Predict sentiment for new unseen sentences

---

## 🛠️ Tech Stack

- **Language:** Python
- **Libraries:** pandas, scikit-learn, matplotlib, seaborn, numpy, regex

---

## 📂 Workflow

1. Load dataset (`sentiment_analysis.csv`)
2. Explore and visualize sentiment distribution
3. Clean and preprocess text
4. Vectorize text using **TF-IDF**
5. Train model using **BernoulliNB**
6. Evaluate with accuracy, precision, recall, F1, and confusion matrix
7. Test model on new custom sentences

---

## 🎯 Learning Outcomes

- Practical understanding of **NLP preprocessing**
- Application of **TF-IDF and Naive Bayes** for text classification
- Ability to evaluate models using multiple metrics
- Exposure to real-world testing beyond the dataset

---

⚡ **This project demonstrates how Natural Language Processing (NLP) and Machine Learning can classify sentiments efficiently with simple but powerful algorithms.**
