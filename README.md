# 📰 News Headline Classification Project

A machine learning project for classifying Turkish news headlines into different categories using TF-IDF vectorization and Logistic Regression.

## Overview

This project demonstrates a complete NLP pipeline for Turkish text classification:
- **Dataset**: TTC-4900 Turkish news dataset (4,900 samples)
- **Categories**: 7 news categories (dunya, ekonomi, kultur, saglik, siyaset, spor, teknoloji)
- **Model**: Logistic Regression with TF-IDF features
- **Performance**: ~90% accuracy

## Features

- ✅ Exploratory Data Analysis (EDA) with visualizations
- ✅ Turkish text preprocessing (lowercasing, punctuation removal, stopwords)
- ✅ TF-IDF vectorization with unigrams and bigrams
- ✅ Multi-class classification with Logistic Regression
- ✅ Comprehensive evaluation metrics (accuracy, F1-score, confusion matrix)
- ✅ Interactive prediction function for new headlines
- ✅ WordCloud visualization of most frequent terms

## Quick Start

1. Install required dependencies:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn nltk wordcloud
```

2. Run the notebook:
```bash
jupyter notebook NewsCategory.ipynb
```

## Results

The model achieves:
- **Overall Accuracy**: 89.8%
- **Best performing category**: Spor (97% F1-score)
- **Worst performing category**: Dunya (85% F1-score)

## Files

- `NewsCategory.ipynb` - Main Jupyter notebook with detailed explanations and code

## Note

Detailed explanations, code comments, and step-by-step analysis are provided within the Jupyter notebook cells. Each section includes comprehensive documentation of the methodology and results.
