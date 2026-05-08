# IMDB Movie Review Sentiment Analysis using RNN

## What is this?

A Recurrent Neural Network (RNN) model that classifies IMDB movie reviews as **positive** or **negative** based on the text content.

## Dataset

- **Records:** 50,000 movie reviews
- **After cleaning duplicates:** 49,582 reviews
- **Classes:** positive (1), negative (0)
- **Source:** IMDB Dataset (50K reviews)

## Data Preprocessing Steps

| Step | Description |
|------|-------------|
| Lowercase | Convert all text to lowercase |
| URL Removal | Remove HTTP/HTTPS links |
| Punctuation Removal | Keep only alphanumeric characters and spaces |
| HTML Tag Removal | Remove `<br />` and other HTML tags |
| Stopword Removal | Remove common English stopwords |
| Stemming | Reduce words to root form using PorterStemmer |

## Model Architecture

- **RNN Layer:** 128 hidden units, 1 layer
- **Activation:** Tanh (RNN), Sigmoid (output)
- **Loss Function:** BCEWithLogitsLoss
- **Optimizer:** Adam (learning rate = 0.001)

## Results

| Metric | Value |
|--------|-------|
| Test Accuracy | **86.99%** |
| Training Epochs | 10 |
| Batch Size | 64 |

## Feature Extraction

- **Method:** TF-IDF (Term Frequency-Inverse Document Frequency)
- **Max Features:** 5,000 most important words

## How It Works

1. **Preprocessing:** Raw review text is cleaned, stopwords removed, and words stemmed
2. **Vectorization:** Text converted to TF-IDF feature vectors (5,000 dimensions)
3. **Model:** RNN processes the sequence and outputs a probability
4. **Prediction:** Probability > 0.5 = POSITIVE, else NEGATIVE

## Requirements

- pandas
- numpy
- nltk
- scikit-learn
- torch

## Sample Predictions

| Review | Sentiment |
|--------|-----------|
| "This movie was amazing! I loved it so much!" | POSITIVE (99.99%) |
| "This movie was terrible and boring. I hated it." | NEGATIVE (0.00%) |

## Key Insights

- RNN works well for sequence data like text
- TF-IDF effectively captures word importance across reviews
- 87% accuracy shows good performance for binary sentiment classification
- Preprocessing (stemming, stopword removal) significantly improves results

## File Structure

## License

MIT
