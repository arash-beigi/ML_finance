Predicting Next-Day Market Direction Using Machine Learning
Project Overview
This project explores the use of machine learning to predict the next-day direction of a financial market using historical price and volume data. Instead of predicting the exact future price, the model focuses on predicting whether the market will move up or down the next day.

Predicting direction is generally more practical for trading strategies because financial prices are highly noisy and difficult to forecast precisely.

Problem Definition
The objective of this project is to build a binary classification model that predicts the direction of the next day’s return.

Target = 1 → the next-day log return is positive (price goes up)
Target = 0 → the next-day log return is negative (price goes down)
The target variable is created by shifting the log return by one day forward so that the model only uses past information to predict the future.

Feature Engineering
Several features were created from historical market data to capture different aspects of market behavior:

Price-based features include returns, lagged returns, and ratios between price and moving averages. These help capture trend and momentum signals.

Volume-based features were also created, including log-transformed volume and rolling statistics of volume, which help represent trading activity and liquidity changes.

Rolling statistical features were used to represent volatility and short-term market behavior.

In addition, common technical indicators such as moving averages, RSI, MACD, and Bollinger Bands can be incorporated to improve signal quality.

Feature engineering is a critical step in financial modeling because raw price data alone usually does not contain enough information for predictive models.

Modeling Approach
Different machine learning models were explored to evaluate predictive performance.

Regression models such as Linear Regression, Random Forest Regression, and XGBoost Regression were initially tested to predict the numerical return. However, these models performed poorly because predicting exact financial returns is extremely difficult.

The main approach therefore shifted to classification, where the model predicts market direction instead of magnitude.

The final model used in this project is XGBoost Classifier, which is a gradient boosting algorithm known for strong performance on structured tabular data.

Class imbalance was also considered during training to ensure the model does not become biased toward predicting only one class.

Results
The trained classifier achieved an accuracy of approximately 55% on the test dataset.

Although this accuracy may seem modest, in financial prediction even small improvements above random guessing (50%) can be meaningful when combined with proper trading strategies and risk management.

The model showed stronger performance in detecting upward movements compared to downward movements, indicating that it captures bullish signals more effectively than bearish ones.

Strategy Evaluation
To understand the practical usefulness of the predictions, a simple trading simulation can be performed where the model’s predictions determine whether to take a position in the market.

The cumulative returns of the model-based strategy can then be compared against a buy-and-hold benchmark to evaluate whether the predictions add value.

Proper evaluation should also consider transaction costs, slippage, and risk metrics.