# ⭐ Amazon Alexa Review -- Sentiment Analysis

A complete machine-learning project that analyzes Amazon Alexa customer
reviews and predicts whether a review is **Positive** or **Negative**.\
Multiple ML models were trained, and **XGBoost achieved the highest
accuracy**.

## 📌 Project Overview

This project focuses on understanding customer sentiment through
machine-learning and NLP. It includes: 
- Cleaning & preprocessing review text
- Performing Exploratory Data Analysis (EDA) 
- Converting text to numerical features (TF-IDF / CountVectorizer)
- Training ML classification models
- Comparing model performances
- Saving the best model for production use

## 📂 Dataset

The dataset contains Amazon Alexa customer reviews with fields such as:
- verified_reviews – review text 
- rating 
- variation 
- feedback (0 = negative, 1 = positive)
- Engineered features such as review length

## 🔧 Technologies Used

-   Python
-   pandas, numpy
-   matplotlib
-   scikit-learn
-   Decision Tree, Random Forest, Xgboost
-   NLTK
-   pickle (for saving models)
-   Jupyter Notebook

## 📊 Exploratory Data Analysis (EDA)

Key analysis performed:

- Distribution of positive vs negative feedback
- Review length patterns
- Missing value checks
- Common words in reviews
- Basic text insights

## 🧹 Text Preprocessing

The review text is cleaned and transformed using:
-   Lowercasing
-   Removing punctuation
-   Tokenization
-   Stopwords removal
-   Lemmatization
-   TF-IDF Vectorization

## 🤖 Models Trained

-   Decision Tree Classifier
-   Random Forest Classifier
-   XGBoost Classifier

## 🏆 Model Performance

**XGBoost achieved the best accuracy among all models.**

Saved using:

    pickle.dump(model_xgb, open('Models/model_xgb.pkl', 'wb'))

## 🧪 Predicting New Sentences

    Input:  "Alexa works great!"
    Output: Positive

## 🔮 Future Enhancements

-   Deploy using Flask/Streamlit
-   Hyperparameter tuning
-   WordCloud & n-gram analysis


