# 🛍️ Amazon Review Sentiment Analysis with NLTK and VADER

## 📘 Project Overview

This project performs **sentiment analysis** on Amazon product reviews using **NLTK** (Natural Language Toolkit) and **VADER** (Valence Aware Dictionary and sEntiment Reasoner).  
It demonstrates how lexicon-based sentiment analysis can extract emotional tone from customer feedback, linking **text sentiment** to **star ratings (1–5)**.

---

## ⚙️ Tools and Libraries

- **Python 3**
- **NLTK** – Natural Language Toolkit for text processing (tokenization, stopwords, etc.)
- **VADER Sentiment Analyzer** – Pre-trained sentiment model for social and review text
- **Pandas** – Data manipulation and analysis
- **Matplotlib / Seaborn** – Data visualization
- **tqdm** – Progress tracking for data processing
- **kagglehub** – For automatic dataset download from Kaggle

---

## 📂 Dataset

**Dataset:** [Amazon Fine Food Reviews (Kaggle)](https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews)

- **File:** `Reviews.csv`
- **Size:** ~568,000 reviews
- **Columns:** `Id`, `ProductId`, `UserId`, `ProfileName`, `HelpfulnessNumerator`, `HelpfulnessDenominator`, `Score`, `Time`, `Summary`, `Text`
- **Target column:** `Score` (1 to 5 stars)

---

## 🧠 Methodology

### 1. Data Loading

The dataset is automatically downloaded using `kagglehub` and read into a Pandas DataFrame.

### 2. Text Preprocessing (example)

- Tokenization using `nltk.word_tokenize()`
- Removal of punctuation and stopwords
- Preparation of clean review text for sentiment scoring

### 3. Sentiment Analysis

- Apply `VADER`’s `SentimentIntensityAnalyzer` to each review text.
- Extract four sentiment metrics:
  - `pos`: Positive sentiment proportion
  - `neg`: Negative sentiment proportion
  - `neu`: Neutral sentiment proportion
  - `compound`: Overall sentiment score (range **–1 to +1**)

### 4. Merging and Visualization

- Combine VADER results with the original dataset using the review `Id`.
- Visualize relationships between sentiment scores and Amazon star ratings using **Seaborn** boxplots and bar charts.

---

## 📊 Key Visualizations

- **Number of Reviews by Star Rating**
- **Average Compound Sentiment by Rating**
- **Positive / Negative / Neutral Sentiment Distributions**

Each visualization reveals how sentiment intensity correlates with user satisfaction levels.

---

## 🧩 Insights

- **Positive sentiment** rises consistently with higher star ratings.
- **Negative sentiment** sharply decreases for 4–5 star reviews.
- **Neutral sentiment** is more common in mid-range (2–3 star) ratings.
- The **compound score** effectively mirrors overall customer satisfaction, validating VADER’s performance on real-world review data.

---

## 🚀 How to Run

1. Clone or download the notebook.
2. Install dependencies:
   ```bash
   pip install nltk seaborn matplotlib pandas tqdm kagglehub
   ```
