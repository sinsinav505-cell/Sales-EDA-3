🛍️ Sales Data Analysis & Prediction — EDA + Machine Learning
📘 Overview

This project explores and predicts product success using a Kaggle-based sales dataset.
It combines Exploratory Data Analysis (EDA) with Machine Learning (ML) techniques to uncover sales patterns, understand customer behavior, and predict a product’s success percentage based on key factors such as rating, price, and marketing spend.

🎯 Objectives

Perform detailed data analysis to understand sales trends.

Identify which products and categories perform best.

Explore correlations between sales, marketing spend, ratings, and success.

Build and evaluate a predictive model for product success.

🧩 Dataset Information

Source: Kaggle (Sales Dataset)
File: dataset.csv

Key Columns
Column	Description
Product_Name	Name of the product
Category	Product category (e.g., Electronics, Home & Kitchen)
Price	Price of the product
Rating	Average customer rating
M_Spend	Marketing expenditure
Sales_y	Yearly sales
Sales_m	Monthly average sales
Success_Percentage	Overall success score of the product
🔍 Exploratory Data Analysis

Key Questions Answered:
1️⃣ Which products achieved the highest success percentage?
2️⃣ Which products generated the most yearly and monthly sales?
3️⃣ How does marketing spend affect total yearly sales?
4️⃣ What correlations exist between rating, price, sales, and success percentage?
5️⃣ Which product categories dominate overall sales?

Visualizations Used:

Bar Plot → Category & Sales comparison

Line Plot → Product-wise trends

KDE Plot → Marketing vs Sales density

Heatmap → Correlation between numerical features

🧠 Predictive Modeling
Model Used:

Linear Regression – to predict product success based on customer ratings.

(Optional Extension) Random Forest Regressor – for better non-linear predictions.

Process:

Split dataset into training and testing sets (80/20).

Trained model using Rating as input (X) and Success_Percentage as output (Y).

Evaluated model performance using:

Mean Squared Error (MSE)

R² Score

Insights:

✅ Higher customer ratings are linked to greater success percentages.
📉 Products with lower ratings tend to have reduced success rates.
📈 The Linear Regression model confirmed a strong positive relationship between Rating and Success_Percentage.

⚙️ Tools & Libraries

Python 3.10+

Pandas → Data cleaning and manipulation

Matplotlib / Seaborn → Visualization

Scikit-learn → Machine Learning (Regression Models)

NumPy → Numerical operations

📊 Results & Key Findings

Marketing spend strongly correlates with yearly sales.

Moderate negative correlation between price and success.

Highly rated products tend to outperform others.

Linear Regression model achieved a reliable R² score, confirming rating’s predictive power.

🚀 Future Improvements

Include multiple independent variables (Price, M_Spend, Sales_y).

Use advanced models like Random Forest or Gradient Boosting.

Deploy model using Streamlit or Flask for interactive prediction.

🏁 Conclusion

This project successfully combines EDA and ML to deliver actionable business insights and predictive intelligence.
It demonstrates how data-driven decisions can help improve sales, pricing, and marketing strategies in a competitive marketplace.
