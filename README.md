# 📰 Fake News Detector

A two-layer fake news detection project that combines a **machine learning model** (which checks *how* a news item is written) with an **AI fact-checker** (which checks *whether the claim is true* using live web search).

> Type any news headline or claim, and the program tells you whether it looks fake or real, and why.

---

## 🔍 How It Works

Fake news can be caught in two different ways, so this project uses two layers:

| Layer | What it checks | Tool used |
|-------|----------------|-----------|
| **1. Style check** | Writing style: sensational words, exaggeration, clickbait patterns | TF-IDF + Logistic Regression (scikit-learn) |
| **2. Fact check** | Whether the claim is actually true, with sources | Google Gemini API + Google Search |

**Why two layers?**
The ML model only learns writing patterns, not facts. A false claim written in a calm, neutral tone (for example, *"Mahatma Gandhi is alive"*) can fool a style-only model. The fact-check layer catches such cases. The final verdict gives priority to the fact check.

```
        News / Claim
             │
     ┌───────┴────────┐
     ▼                ▼
 Style check      Fact check
 (ML model)     (Gemini + Search)
     │                │
     └───────┬────────┘
             ▼
       Final Verdict
```

---

## ✨ Features

- Trains a text classifier on real vs. fake news data
- Shows model performance (precision, recall, F1-score)
- Style prediction with a confidence score, and an **UNSURE** result when the model isn't confident
- Live fact-checking with web sources
- Automatic fallback if the search quota is finished
- Interactive mode: keep entering news until you type `exit`
- Works with the Kaggle dataset, or with a built-in demo dataset

---

## 🛠️ Tech Stack

- **Python 3**
- **pandas**: data handling
- **scikit-learn**: TF-IDF vectorizer and Logistic Regression
- **Google Gemini API** (`google-genai`): fact-checking with Google Search grounding

---

## 🚀 Getting Started

### 1. Install the requirements

```bash
pip install pandas scikit-learn google-genai
```

### 2. Get a Gemini API key

Create a free key at [aistudio.google.com](https://aistudio.google.com).

### 3. Add your key

Either paste it in the `API_KEY` line at the top of `fake_news_detector.py`:

```python
API_KEY = "your-key-here"
```

or set it as an environment variable (recommended):

```bash
export GEMINI_API_KEY="your-key-here"      # Mac / Linux
set GEMINI_API_KEY=your-key-here           # Windows
```

> ⚠️ **Never upload your real API key to GitHub.**

### 4. (Optional) Add the dataset

Download the [Fake and Real News Dataset](https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset) from Kaggle and place `Fake.csv` and `True.csv` in the same folder as the script.

If these files are not present, the program automatically uses a small built-in demo dataset (40 headlines), which is enough to try the project but not for reliable accuracy numbers.

### 5. Run

```bash
python fake_news_detector.py
```

It also runs in **Google Colab**: paste the code in a cell, run it, and type your news in the box that appears.

---

## 💻 Example

```
News/claim: Mahatma Gandhi is alive

1) Style check (ML model): UNSURE (58.3% confident)

2) Fact check (Gemini):
   🚨 JHOOTH
   Mahatma Gandhi was assassinated on 30 January 1948...

🏁 FINAL VERDICT: 🚨 JHOOTH  (fact check ko priority di gayi hai)
```

*(Sample output for illustration. Actual results may vary.)*

---

## 📁 Project Structure

```
fake-news-detector/
├── fake_news_detector.py   # Main script (training + checking)
├── README.md               # Project documentation
├── Fake.csv                # (optional) Kaggle dataset
└── True.csv                # (optional) Kaggle dataset
```

---

## ⚠️ Limitations

- The style model learns **writing patterns, not facts**, so it can miss well-written false claims.
- It is trained on long news articles, so its confidence on very short claims is less reliable.
- The Kaggle dataset has known biases (for example, source-specific patterns), so very high accuracy on it may not carry over to news from other sources.
- Gemini can also make mistakes, so always check the sources it shows.
- This is a learning project and a helper tool, not a final authority. Important decisions should be based on trusted sources.

---

## 🔮 Future Improvements

- Web interface (Streamlit or Flask)
- Stronger models (for example, transformer-based like BERT)
- Evaluation on additional datasets such as LIAR
- Support for Hindi and other Indian languages
- Browser extension for checking news while browsing

---

## 📚 Dataset

[Fake and Real News Dataset](https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset) by Clément Bisaillon (Kaggle).

---

## 📄 License

This project is for educational purposes.
