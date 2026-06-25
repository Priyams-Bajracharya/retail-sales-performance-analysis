# Superstore Sales EDA

Exploratory data analysis on a retail superstore dataset covering 4 years of transaction data (2014–2017) across the United States. The goal is to uncover actionable business insights around sales performance, profitability, discount strategy, and regional trends.

## Tools & Libraries
- Python, pandas, NumPy
- Matplotlib, Seaborn
- Jupyter Notebook

## Dataset
- **Source:** Superstore Sales Dataset (CSV)
- **Size:** 9,994 transactions, 21 columns
- **Period:** January 2014 – December 2017
- **Fields:** Order details, customer info, product category/sub-category, sales, profit, discount, region, state

## Analysis Structure

### Phase 1 — Data Overview & Health Check
- No missing values or duplicates found
- Converted Order Date and Ship Date from object to datetime

### Phase 2 — Time Analysis
- Order volume increased steadily from 2014 to 2017
- Strongest growth observed in 2016–2017

### Phase 3 — Core KPIs
- Total Sales: $2.29M | Total Profit: $286.4K | Total Orders: 9,994
- 1,871 transactions (18.7%) were unprofitable
![Losses by Category](visuals/Losses_by_category.png)

### Phase 4 — Category & Sub-Category Performance
- Technology is the most profitable category ($145.5K total profit, $78.75 avg per transaction)
- Furniture is the most problematic — Tables and Bookcases generate net losses despite high sales volume
- Copiers, Phones, and Accessories are the top profit-driving sub-categories

![Profit by Category](visuals/Profit_by_category.png)
![Profit by Sub-Category](visuals/Profit_by_sub_category.png)

### Phase 5 — Regional & State Analysis
- West region leads in both sales ($725K) and profit ($108K)
- Central region underperforms — higher sales than South but lower profit ($39.7K)
- Texas, Ohio, Pennsylvania, Illinois, and North Carolina are the top loss-making states
- Pennsylvania appears in both top 5 sales and top 5 loss states — a key inefficiency

![Sales and Profit by Region](visuals/Sales_and_profit_by_region.png)
![Top 5 States with Losses](visuals/Top_5_states_with_losses.png)

### Phase 6 — Discount Analysis
- Discount and Profit have a negative correlation of -0.22
- Transactions with discounts above 20% consistently result in losses
- Loss deepens significantly in the 0.4–0.6 discount range

![Profit and Discount Relationship](visuals/Profit_and_discount_relationship.png)
![Mean Profit for Discount Ranges](visuals/Mean_profit_for_discount_ranges.png)

### Phase 7 — Loss Analysis by Sub-Category
- Binders (-$38.5K), Tables (-$32.4K), and Machines (-$30.1K) are the top loss-making sub-categories
- These sub-categories also carry the highest average discounts: Binders (37%), Machines (31%), Tables (26%)
- Confirms that losses are discount-driven, not demand-driven

![Losses by Sub-Category](visuals/Losses_by_sub_category.png)

## Key Business Recommendations

1. **Cap discounts at 20%** — Discounts above 20% consistently erode profit. Enforcing this ceiling would protect margins across all categories.

2. **Review pricing for Binders, Tables, and Machines** — These three sub-categories account for over $100K in combined losses, driven by excessive discounting rather than weak demand.

3. **Prioritize Technology in resource allocation** — Technology yields nearly 9x higher profit per transaction than Furniture ($78.75 vs $8.70). Shift marketing and inventory focus accordingly.

4. **Audit discount practices in Texas, Pennsylvania, and Ohio** — These states generate high sales but disproportionate losses, suggesting local discounting is undermining margins.

5. **Investigate Central region inefficiencies** — Central has more sales than South but lower profit, indicating a product mix or pricing issue that warrants a targeted review.

## Repository Structure
```
├── data/
│   └── Superstore.csv
├── notebooks/
│   └── retail_sales_eda.ipynb
├── visuals/
└── README.md
```
