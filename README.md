# E-Commerce Sales Data Analyzer (End-to-End-Project)

An end-to-end Python data analysis project that simulates, cleans, analyzies, and visualize **1,000 e-commerce customer orders** to uncover revenue insights and discount performance.
---
## Project Workflow (End-to-End pipeline)

1.**Data Generation (Numpy):** Generated 1,000 synthetic customer transactions including order amounts, quantities, and discount tiers ('0%', '10%', '20%'), intentionally invalid negative entries to mimic real-world raw data.
2 **Data Cleaning:** Applied boolean array masking ('order_amount > 0') to remove 15 corrupted records while keeping quantities and discount aligned across all 985 valid orders.
3 **Business KPI Analysis:** Computed Gross Revenue, Total Discount Given, Net Revenue, and Average Order Value (AOV).
4 **Data Visualization (Matplotlib):** Built a side-by-side dashboard comparing Net Revenue across discount tiers and the overall distribution of order values.

## key Business Findings

| Business Metric | Value |
| :----| : ---:  |
|**Raw Orders Processed** | 1,000 |
| **Invalid Records Cleaned** | 15 |
| **Valid Orders Analyzed** | 985 |
| **Total Gross Revenue** | rs79,59,624.|
| **Total Discount Given** | rs5,74,498.|
| **Total Net Revenue** | rs73,85,125.50|
| **Average Order Value (AOV)** | rs7,497.59 |

---

## Actionable Business Insight
   **Full-price Demand is Strong:** The 0% Discount tier generates the highest share of the revenue, showing that customers are willing to buy without heavy discounting.
   **Order Concentration:** Most transactions cluster below rs10,000, with an average order size of -rs7,498.

   ---
   ## Tech Stack
   ** Language:** Python 3
   **Libraries:** Numpy, Matplotlib
   
