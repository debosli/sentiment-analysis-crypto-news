# Crypto News Sentiment Analysis

> An NLP pipeline that cleans 31,000 crypto news articles and trains classifiers to predict whether a story is positive, negative or neutral.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-NLP-154F5B?style=flat)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

## Dataset

31,037 articles from CoinTelegraph, CryptoNews and CryptoPotato, published between October 2021 and December 2023. Each row has the title, full text, source, subject and a sentiment label (class, polarity and subjectivity).

## Pipeline

1. **Cleaning:** lowercasing, removing punctuation, numbers and stopwords, then lemmatizing with NLTK.
2. **Exploration:** class balance, polarity and subjectivity distributions, word clouds per sentiment.
3. **Features:** TF-IDF vectors of the cleaned text.
4. **Models:** Logistic Regression, Multinomial Naive Bayes and a Support Vector Machine, compared on the same train/test split.

## Results

| Model | Accuracy |
|---|---|
| **Logistic Regression** | **80.2%** |
| Support Vector Machine | 79.1% |
| Multinomial Naive Bayes | 55.7% |

Logistic Regression gives the best balance of accuracy and speed, which makes it a good fit for scoring a live news feed.

## Run it

```bash
git clone https://github.com/debosli/sentiment-analysis-crypto-news.git
cd sentiment-analysis-crypto-news
pip install -r requirements.txt
jupyter notebook "Sentiment analysis (Crypto News)/Crypto_News.ipynb"
```

The notebook downloads the NLTK stopwords, tokenizer and WordNet data on first run.

## Project structure

```
├── Sentiment analysis (Crypto News)/
│   ├── Crypto_News.ipynb   # full analysis and model training
│   └── cryptonews.csv      # dataset
├── requirements.txt
└── README.md
```

## Ideas for next steps

- Fine-tune a transformer (FinBERT or IndoBERT style) and compare against TF-IDF baselines
- Join sentiment with daily BTC price to test whether news tone leads price moves
- Serve the best model as a small API for real time scoring

## License

MIT
