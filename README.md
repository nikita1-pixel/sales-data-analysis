# Sales & SQL Data Analysis

Data-analysis projects in Python: cleaning and exploring sales data with **pandas**,
running **SQL JOINs** on a real e-commerce dataset, and visualizing the results with
**Matplotlib**.

**Tech:** Python · pandas · SQL (SQLite) · Matplotlib · Jupyter

## What's inside

### 1. Sales analysis with pandas (`analysis.py`)
Loads a sales dataset, handles missing values, cleans inconsistent text, engineers a
`revenue` column, then groups and aggregates to answer business questions
(revenue by region, top salespeople, category split). Produces three charts:

![Revenue by Region](region_revenue.png)
![Top Salesperson](top_salesperson.png)
![Category Split](category_split.png)

### 2. SQL JOINs on real Olist data (`kaggle_joins.py`)
A 3-table **chain JOIN** (order items → orders → customers) on the real
[Brazilian E-Commerce dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce),
loaded into SQLite, to compute revenue by customer state:

![Revenue by State](revenue_by_state.png)

### 3. SQL practice (`joins_practice.py`, `sql_practice.py`)
INNER / LEFT joins, aggregates across joins, `COALESCE`, `GROUP BY` / `HAVING`.

### 4. Notebook (`sales_analysis.ipynb`)
The analysis explored interactively in Jupyter.

## Run it
```bash
pip install pandas matplotlib
python generator_data.py   # creates sales.csv (sample data)
python analysis.py         # runs the analysis + saves the charts
```

For the Olist JOINs, download the three CSVs
(`olist_customers_dataset.csv`, `olist_orders_dataset.csv`, `olist_order_items_dataset.csv`)
from [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) into this
folder, then run `python kaggle_joins.py`.

> Note: the large Olist CSVs and the generated `.db` files are intentionally **not**
> committed — they're re-downloadable from Kaggle and rebuilt by the scripts.
