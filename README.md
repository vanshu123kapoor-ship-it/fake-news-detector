# Fake News Detector

A two-layer fake news detection project:
1. Style check: TF-IDF + Logistic Regression model that checks the writing style.
2. Fact check: Gemini API with Google Search to verify the claim.

## How to run
1. pip install pandas scikit-learn google-genai
2. Get a Gemini API key from aistudio.google.com
3. Put it in the API_KEY line (don't upload your key!)
4. Run fake_news_detector.py and type a news or claim

## Dataset (optional)
Kaggle "Fake and Real News Dataset": put Fake.csv and True.csv in the same folder.
Without them, the code uses a small demo dataset.dal 
