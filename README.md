# Fake News Classification

Resume-ready NLP project for classifying news text as fake or real with a trained Logistic Regression model and a Streamlit app for live inference.

## What This Project Demonstrates

- NLP preprocessing and text normalization
- TF-IDF feature engineering
- Supervised text classification
- Model comparison and evaluation
- Production-style inference with serialized artifacts
- Streamlit deployment readiness

## Included Files

- `app.py` - Streamlit application for predictions
- `NLP - Fake News Classification using Machine Learning Classifier.ipynb` - notebook with EDA, preprocessing, training, and evaluation
- `logistic_regression_tfidf.pkl` - saved model and vectorizer bundle
- `nltk.txt` - NLTK resource notes

## How to Run

1. Install the dependencies from `requirements.txt`.
2. Make sure `logistic_regression_tfidf.pkl` is in the same folder as `app.py`.
3. Run the app with Streamlit.

```bash
streamlit run app.py
```

## Dataset

The notebook uses a public fake-news dataset containing a news title, article text, and binary label.

## Notes for GitHub

Create a new repository from this folder if you want the contributor graph to show only your account. That is the cleanest way to avoid old commit authors from the previous workspace history appearing on the repo.
