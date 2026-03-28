# sephora-product-analysis
# Sephora Product Analysis

A machine learning project that predicts the price of Sephora products
using product features like brand, category, rating, and popularity.

## Dataset
[Sephora Products and Skincare Reviews](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews) from Kaggle.
- 8,494 products across 9 categories
- 27 features per product

## What I Did
- Explored and cleaned the dataset (handled missing values, removed outliers)
- Applied one-hot encoding to categorical features (brand, category)
- Trained a Random Forest Regressor with 100 estimators
- Evaluated model performance and analyzed feature importance

## Results
| Metric | Value |
|--------|-------|
| MAE | $26.23 |
| R² Score | 0.193 |

The model predicts well for products under $100 but struggles
with premium/luxury products due to limited examples in the dataset.

## Key Findings
- Loves count, rating, and reviews account for ~60% of model decisions
- Fragrances and Tom Ford products are significantly more expensive
- Brand alone is not a strong predictor of price

## Possible Improvements
- Include review text data (NLP on ingredients column)
- Use more advanced models like XGBoost or LightGBM
- Collect more examples of luxury products

## Tools Used
- Python, Pandas, NumPy
- Scikit-learn (Random Forest)
- Matplotlib, Seaborn
- Google Colab

## Author
Built as a first ML project — learning by doing!
