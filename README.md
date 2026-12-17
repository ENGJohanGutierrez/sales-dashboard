# Sales dashboard 2025

Cleaning and analysis of a practice sales dataset with 3,090 rows from five Colombian cities, done with Python, pandas and matplotlib.

## Cleaning

- Removed 90 duplicated rows and 97 incomplete rows.
- Unified city names typed in different ways.
- Converted dates and prices to a single format.

The result has 2,903 orders.

## Findings

- Total sales were 640.9 million COP.
- December was the strongest month.
- Electronics was the largest category, with 494.3 million COP.
- Three products (speakers, headphones and jackets) make up 80% of sales.

![Dashboard](images/dashboard.png)
![Pareto analysis](images/pareto.png)

## Run

```
pip install -r requirements.txt
jupyter notebook Dashboard.ipynb
```
