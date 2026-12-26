# Data Visualization: Electronics Store Sales Dashboard

Task from my Data Analysis diploma (Mazen Analytics). I built an interactive **Excel dashboard** that tells the sales story of an electronics store from January to June 2025.

This is My First Dashboard.


![Sales Dashboard](image/dashboard.png)





https://github.com/user-attachments/assets/b5dda614-d614-40b4-9451-2969311ac46f




**Tools:** Excel (Pivot Tables, Pivot Charts, Slicers, Timeline, dashboard design)

## Business scenario

The sales manager of an electronics store wants visualizations, not just tables, to understand performance: which products drive revenue, which regions perform best, and how sales change over time. The data has 30 sales transactions across 7 products and 4 regions (Cairo, Giza, Alexandria, Mansoura).

**File:** [Electronics_Store_Dashboard.xlsx](tasks/Electronics_Store_Dashboard.xlsx)

## Dashboard

| Component | What it shows |
|---|---|
| KPI cards | Total sales 853,700, total quantity 541 units, and 90% of the 950,000 sales target |
| Line chart | Monthly sales, January to June |
| Pie chart | Share of each region in total sales (Giza 34.7%, Alexandria 34.2%, Cairo 22.2%, Mansoura 8.9%) |
| Clustered bar | % of units sold vs % of sales value, by product |
| Column chart | Sales by product |
| Timeline and Slicers | Filter the whole dashboard by date, product and region |

**Choosing the chart by the question:** bar chart to compare products, line chart for change over time, pie chart for each part's share of the total.

## Key findings

- **Laptops drive the business.** Laptops bring in 495,000, about 58% of all sales. The top 5 products are Laptop, 24" Monitor (104,000), 27" Monitor (84,000), Headphones (78,000) and Keyboard (36,000).
- **Best and worst product by revenue:** Laptop (495,000) vs Mouse (23,700). A laptop brings in about 21 times the revenue of a mouse.
- **Regions:** Giza (296,250) and Alexandria (292,000) are almost equal and together make about 69% of sales. Cairo follows with 189,250, and Mansoura is lowest with 76,200.
- **Trend:** sales grew from 74,700 in January to 170,000 in June, with ups and downs along the way. May was the best month (182,200). Q2 sales (484,650) were about 31% higher than Q1 (369,050).
- **Concentration risk:** the top 2 products make about 70% of sales, and the top 4 make about 89%.

## Extra insight: more units does not mean more revenue

Mouse, headphones, wireless charger and keyboard make up **90% of units sold** but only **20% of revenue**. Laptops and the two monitors make up only **10% of units** but **80% of revenue**. The mouse is the best seller by units (158) and the lowest by revenue (23,700).

**Why it matters:** judging a product by units sold alone is misleading. The real revenue comes from the expensive devices, so their stock needs protection.

## Recommendation

Sell accessories (mouse, keyboard, headphones) in **bundles with laptops**. This uses the strong laptop demand to lift accessory sales.

**Limitations:** the analysis is based on revenue, not profit, because the data has no profit margin. The dataset is small (30 transactions), so patterns should be confirmed with more data.

## Skills practiced

Pivot Tables · Pivot Charts · Slicers and Timeline · Choosing the right chart · KPI cards · Dashboard layout and design · Telling a story with data · Turning numbers into a business recommendation
