# Zomato Restaurant Rating & Cost for Two

Analysis of 51,717 Zomato restaurant listings in Bangalore, to find out what drives the **approximate cost for two people**.

**Status:** data cleaning and exploratory analysis are done. Regression models are the next step.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## What I did
- Checked data types, distributions, outliers and missing values
- Dropped `dish_liked` and `phone`, and rows missing key values (43,533 of 51,717 rows kept)
- Cleaned `rate` (`"4.1/5"` to `4.1`) and removed rows marked `NEW` or `-`
- Cleaned `approx_cost(for two people)` (`"1,200"` to `1200`)
- Studied how cost relates to rating, votes, restaurant type and location

## Key findings
- **Location matters.** Sankey Road, Lavelle Road and Race Course Road have the highest average cost for two. Sankey Road has only 26 listings, so read it with caution.
- **Restaurant type matters.** Fine dining costs far more than quick bites.
- **Rating and votes are only moderately linked to cost** (correlations of 0.39 and 0.37).
- About 59% of listings accept online orders, and about 12% offer table booking.

![Top locations by average cost](images/top_locations_by_cost.png)
![Cost for two by restaurant type](images/cost_by_restaurant_type.png)
![Correlation heatmap](images/correlation_heatmap.png)

## Dataset
[Zomato Bangalore Restaurants on Kaggle](https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants). The file is too large for GitHub, so it is not included here.

## How to run
1. Download `zomato.csv` from the link above and put it in this folder.
2. Run `pip install -r requirements.txt`.
3. Open `zomato_analysis.ipynb` in Jupyter and run all cells.

## Next steps
- Encode location, restaurant type and cuisines
- Train and compare regression models for cost for two
- Try predicting the restaurant rating
