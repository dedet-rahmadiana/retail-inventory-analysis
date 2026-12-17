# Retail Inventory Analysis

### Inventory Optimization, Return Risk & Financial Simulation

**Author:** Dedet Rahmadiana

**Program:** Data Analytics & Business Intelligence (DABI Batch 2 - Weekdays), Dibimbing.id

---

## Project Overview

This project analyzes retail inventory performance to identify inventory accumulation, long-aged stock, return risks, and opportunities for inventory optimization.

The objective is to transform inventory data into actionable business recommendations that support operational efficiency and profitability.

## Business Objectives

- Evaluate overall inventory performance.
- Identify long-aged and unsold inventory.
- Analyze inventory exposure across distribution centers and product categories.
- Assess product return risks and profitability.
- Develop inventory clearance and product bundling strategies.
- Build interactive dashboards for business monitoring.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Google Colab
- Tableau
- Exploratory Data Analysis (EDA)

## Dataset

- Source: Looker eCommerce dataset
- Total inventory records: 490,705
- Distribution centers: 10
- Analysis reference date: January 21, 2024
- Currency assumption: USD

## Analytical Methodology

1. Data Understanding
2. Data Cleaning and Preparation
3. Exploratory Data Analysis
4. Inventory Performance Analysis
5. Inventory Aging Analysis
6. Distribution Center and Product Analysis
7. Return Risk and Profitability Analysis
8. Market Basket Analysis
9. Product Bundling Strategy
10. Financial Simulation and Sensitivity Analysis
11. Tableau Dashboard Development
12. Business Recommendations

## Key Findings

| Key Performance Indicator | Result |
|---|---:|
| Total Inventory | 490,705 |
| Sold Inventory | 181,759 |
| Unsold Inventory | 308,946 |
| Sell-Through Rate | 37.04% |
| Unsold Inventory Cost | $8.85M |
| Long-Aged Inventory Cost (>365 days) | $6.68M |
| Average Unsold Inventory Age | 742 days |
| Unsold Items Aged >365 Days | 75.46% |
| Observed Return Rate | 28.56% |

## Financial Simulation

A controlled product bundling pilot was evaluated to support aged inventory clearance while considering product return risks.

| Simulation Indicator | Result |
|---|---:|
| Selected Discount | 20% |
| Expected Profit - Moderate Scenario | $1,879.41 |
| Expected Selected Parka Stock Reduction | 39.29% |
| Break-Even Discount | 47.21% |

The simulation indicates that bundling may support inventory clearance. However, individual clearance provides higher expected profit at equal sales volumes.

A controlled pilot is recommended before wider implementation.

## Interactive Tableau Dashboards

### 1. Retail Inventory Performance Dashboard
![Retail Inventory Performance Dashboard](retail_inventory_dashboard.png)
[View Interactive Dashboard](https://public.tableau.com/views/Dashboard1_17959645615160/InventoryPerformanceDashboard)

### 2. Return Risk & Profitability Dashboard
![Return Risk and Profitability Dashboard](return_risk_dashboard.png)
[View Interactive Dashboard](https://public.tableau.com/views/ReturnRiskProfitabilityDashboard/ReturnRiskProfitability)

### 3. Bundling & Financial Simulation Dashboard
![Bundling and Financial Simulation Dashboard](financial_simulation_dashboard.png)
[View Interactive Dashboard](https://public.tableau.com/views/BundlingFInancialSimulationDashboard/RetailBundlingandFinancialSimulationDashboard)

## Python Notebook

[View Complete Python Analysis](retail_inventory_analysis.ipynb)

The notebook contains data preparation, exploratory analysis, visualizations, financial simulations, and analytical outputs.

The original source datasets are required to reproduce the analysis.


## Final Project Presentation

[View Full Project Presentation (PDF)](retail_inventory_final_presentation.pdf)

The presentation includes detailed analysis, business insights, financial simulations, interactive dashboards, and strategic recommendations.
## Business Recommendations
### Short-Term

- Prioritize high-value, long-aged inventory.
- Conduct controlled clearance and bundling pilots.
- Investigate major product return drivers.

### Medium-Term

- Review demand forecasting and purchasing strategies.
- Improve inventory replenishment decisions.
- Monitor promotional profitability and return risks.

### Long-Term

- Establish inventory aging and performance KPIs.
- Strengthen data-driven inventory management.
- Utilize interactive dashboards for continuous monitoring.

## Limitations & Assumptions

- The dataset is synthetic.
- USD is assumed as the reporting currency.
- Inventory creation dates are used as an inbound proxy.
- Recorded inventory costs represent potential financial exposure, not actual losses.
- Financial simulation results are estimates, not realized profits.
- Business recommendations require further operational validation.

## Project Reflection

This project strengthened my ability to combine technical analytical skills with business knowledge, evaluate financial implications, understand data limitations, and develop actionable business recommendations.

## Connect with Me

- [GitHub Profile](https://github.com/dedet-rahmadiana)
- [LinkedIn](https://www.linkedin.com/in/dedet-rahmadiana)

---

*Turning data into insights, and insights into business value.*
