# Sentiment Analysis using Machine Learning

## Oasis Infobyte Internship

### Data Analytics - Level 1 - Task 4

---

# Project Overview

This project focuses on building a Machine Learning model to classify text data into different sentiment categories using Natural Language Processing (NLP) techniques.

The project includes data cleaning, text preprocessing, feature extraction using TF-IDF, machine learning model training, evaluation, and sentiment prediction.

---

# Objective

The objective of this project is to analyze tweet data and classify user opinions into three sentiment categories:

- Positive
- Negative
- Neutral

using machine learning algorithms.

---

# Dataset Description

## Twitter Sentiment Analysis Dataset

The dataset contains tweets along with their corresponding sentiment labels.

### Features:

- **id** - Unique identifier for each tweet
- **entity** - Topic or entity related to the tweet
- **sentiment** - Sentiment category of the tweet
- **text** - Tweet content

---

# Technologies Used

- Python
- Pandas
- NumPy
- NLTK
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

# Project Workflow

## 1. Data Loading and Exploration

Performed initial analysis:

- Loaded dataset using Pandas
- Checked dataset shape
- Examined column names
- Checked data types
- Analyzed missing values
- Studied sentiment distribution

---

# 2. Data Cleaning

Performed data cleaning operations:

- Removed records with missing text values
- Removed irrelevant sentiment category
- Checked class distribution after cleaning

Final sentiment classes:

- Positive
- Negative
- Neutral

---

# 3. Text Preprocessing

Applied Natural Language Processing techniques:

- Converted text into lowercase
- Removed URLs
- Removed punctuation
- Removed numbers
- Removed stopwords
- Created cleaned text column

Example:

Before:

```
I am getting on borderlands and I will kill you
```

After:

```
getting borderlands kill
```

---

# 4. Sentiment Label Encoding

Machine learning algorithms require numerical labels.

Sentiment classes were encoded as:

```
Negative → 0
Neutral  → 1
Positive → 2
```

---

# 5. Train-Test Split

The dataset was divided into:

- 80% Training Data
- 20% Testing Data

Training Samples:

```
48896
```

Testing Samples:

```
12224
```

---

# 6. TF-IDF Feature Extraction

TF-IDF (Term Frequency-Inverse Document Frequency) was applied to convert text data into numerical vectors.

The extracted features were used for training machine learning models.

---

# Machine Learning Models Used

## 1. Multinomial Naive Bayes

Naive Bayes is a classification algorithm suitable for text-based problems.

Accuracy:

```
71.95%
```

---

## 2. Logistic Regression

Logistic Regression was used for sentiment classification.

Accuracy:

```
75.71%
```

Logistic Regression achieved better performance and was selected as the final model.

---

# Model Evaluation

The final model was evaluated using:

- Accuracy Score
- Precision
- Recall
- F1-score
- Confusion Matrix

The confusion matrix helps understand correct and incorrect sentiment predictions.

---

# Output Files

The output folder contains:

```
output

├── sentiment_distribution.png
├── model_accuracy_comparison.png
├── confusion_matrix.png
├── cleaned_sentiment_dataset.csv
└── model_results.csv
```

---

# Project Structure

```
DataAnalytics-L1-Task4-SentimentAnalysis

│
├── Sentiment_Analysis.ipynb
│
├── README.md
│
├── sentiment_dataset.csv
│
└── output
    │
    ├── sentiment_distribution.png
    ├── model_accuracy_comparison.png
    ├── confusion_matrix.png
    ├── cleaned_sentiment_dataset.csv
    └── model_results.csv
```

---

# Key Results

- Successfully cleaned and processed tweet data.
- Converted text into numerical features using TF-IDF.
- Trained multiple machine learning classification models.
- Achieved **75.71% accuracy using Logistic Regression**.
- Built a model capable of classifying tweets into Positive, Negative, and Neutral sentiments.

---

# Conclusion

This project demonstrates the application of Natural Language Processing and Machine Learning for sentiment classification.

By applying text preprocessing, TF-IDF feature extraction, and classification algorithms, the model successfully identified sentiment patterns from tweets.

This project highlights how NLP techniques can be used for understanding customer opinions, feedback analysis, and large-scale text analytics.