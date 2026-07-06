# amazon-data-cleaning-eda
End-to-end data cleaning and exploratory analysis of 1,465 Amazon product listings using Python, Pandas, and Matplotlib.
## Data set
The dataset I used is the Amazon Product Dataset from Kaggle. It contains 1,465 rows and 16 columns with information about Amazon product listings including prices, ratings, categories, and customer reviews.
##Overview
I cleaned the raw data, performed exploratory analysis to compare product categories, and visualized the findings using bar charts.
## Objective
- Which product category has the highest customer engagement measured by total number of ratings?
- Which product category has the highest average customer rating among categories with at least 20 products?
- Is there a correlation between discount percentage and customer rating?
- Validate the discount_percentage column by independently calculating median discount from price columns and comparing the two.
## Tool And Libraries
- Python
- Pandas — data cleaning, groupby analysis
- Matplotlib — data visualization
- zipfile — reading CSV directly from zip archive

## Data Cleaning Steps
- **Price columns:** removed ₹ symbol and comma separators, 
  converted to float using pd.to_numeric(errors='coerce')
- **Rating column:** handled malformed '|' values using 
  pd.to_numeric(errors='coerce'), validated range (0–5)
- **Rating count:** removed comma separators, filled 2 
  missing values using category-wise median instead of 
  global median to preserve category-level differences
- **Discount percentage:** removed % symbol, converted to 
  numeric, cross-validated against price columns 
  (median ~50% matched independent calculation of ~51%)
- **Root category:** extracted from pipe-delimited category 
  strings by splitting on '|' and taking the first segment

## Key Findings
- Electronics dominates customer engagement with 15.8M total 
  ratings — roughly 2x Computers&Accessories (7.7M) and 5x 
  Home&Kitchen (3M)
- OfficeProducts has the highest average rating (4.31) among 
  reliable categories (20+ products), followed by 
  Computers&Accessories (4.15), Electronics (4.08), and 
  Home&Kitchen (4.04)
- Popularity and quality don't move together — the most 
  engaged category (Electronics) is not the highest rated
- Weak negative correlation (-0.155) between discount 
  percentage and rating — directionally consistent with 
  hypothesis but too small to be practically meaningful

## Visualizations
![Total Ratings by Category](total_ratings_by_category.png)
![Average Rating by Category](avg_rating_by_category.png)

## How to Run
1. Clone the repository
2. Download the Amazon Product Dataset from Kaggle and place 
   amazon.csv.zip in the project folder
3. Install required libraries:
   pip install pandas numpy matplotlib
4. Open amazon_data_cleaning.ipynb in Jupyter Notebook
5. Run all cells from top to bottom.
