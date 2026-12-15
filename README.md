# final-project-financial-news-sentiment-market-trends
Financial news sentiment analysis using FinBERT and stock market data.



## 1. Project Overview

This project uses Artificial Intelligence to analyze financial news and study its relationship with stock market movements.

I used a pre-trained language model called FinBERT to classify financial news into three categories:

- Positive
- Negative
- Neutral

## 2. Dataset

Dataset: US Stock News with Price

Source: https://huggingface.co/datasets/oliverwang15/us_stock_news_with_price

The dataset contains financial news headlines and historical stock price information.

## 3. Technologies Used

- Python
- Google Colab
- Pandas
- Matplotlib
- Hugging Face Transformers
- FinBERT
- PyTorch

## 4. Project Workflow

1. Load the dataset.
2. Clean and preprocess the data.
3. Perform Exploratory Data Analysis (EDA).
4. Load the pre-trained FinBERT model.
5. Analyze financial news sentiment.
6. Calculate sentiment scores.
7. Calculate next-day stock returns.
8. Compare sentiment with stock market movements.

## 5. Main Results

- Training records: 82,864
- Testing records: 22,643
- Neutral sentiment was the largest category in the training data.
- Training correlation: +0.0046
- Testing correlation: -0.0048

The correlation results were very close to zero. This suggests that sentiment alone had almost no linear relationship with next-day stock returns in this analysis.

## 6. Conclusion

This project shows how Artificial Intelligence and Natural Language Processing can be used to analyze financial news.

However, news sentiment alone was not a reliable indicator of next-day stock returns in this analysis.

## 7. Future Improvements

- Combine sentiment with more financial indicators.
- Group news by company and trading date.
- Explore more advanced stock market analysis methods.
