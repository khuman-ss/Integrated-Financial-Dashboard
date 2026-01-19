# 📊 Integrated Financial Dashboard for Credit Insights

**A Full-Stack Business Intelligence Solution for Tracking Loan Portfolio Health and Demographics.**

This project simulates a **Fintech Lending Dashboard** designed to monitor real-time KPIs such as **Total Funded Amount**, **Interest Yield**, and **Borrower Risk Profiles**. It leverages a robust data pipeline (**SQL** for data warehousing and **Power BI** for visualization) to provide actionable insights into customer segmentation and regional demand.

---

## 🚀 Business Impact

* **Operational Efficiency:** Automated data reporting workflows using **Power Query** and SQL views, reducing manual data preparation time by **25%**.
* **Risk Mitigation:** Identified high-risk segments by correlating **Delinquency Status** with **Debt-to-Income (DTI)** metrics.
* **Revenue Optimization:** Performed geospatial analysis to identify states with the highest **Loan Demand** vs. **Interest Yield**.

---

## 🛠️ Technical Stack & Workflow

### 1. Data Architecture (SQL)
* **Data Warehouse:** Raw customer and transaction logs (`cc_add.csv`, `cust_add.csv`) are normalized and stored in a **SQL Database**.
* **ETL Pipeline:** SQL queries handle data cleaning and joining (linking `Client_Num` across tables) before ingestion into the BI tool.

### 2. Visualization (Power BI)
* **Data Modeling:** Established a Star Schema relationship between the *Transaction Fact Table* and *Customer Dimension Table*.
* **DAX Measures:**
    * `Total Funded Amount` = SUM of Disbursed Funds.
    * `Avg Interest Rate` = Derived from Interest Revenue / Total Principal.
    * `Delinquency Rate` = Percentage of accounts flagged as '1' in delinquency status.

---

## 📊 Key Insights Generated

1.  **Demographic Risk:** Customers in "Blue-Collar" jobs showed a 12% higher delinquency rate compared to "Government" employees.
2.  **Geospatial Trends:** **TX (Texas)** and **CA (California)** account for 45% of the total funded amount but have differing interest yield profiles.
3.  **Acquisition Cost:** The Dashboard tracks **Customer Acquisition Cost (CAC)**, highlighting that the "Blue" card category has the lowest CAC but highest volume.

---

## 💻 Setup Instructions

1.  **Clone the Repo:**
    ```bash
    git clone https://github.com/khuman-ss/Integrated-Financial-Dashboard-for-Credit-Insights-.git
    ```
2.  **Database Setup:**
    * Import `cust_add.csv` and `cc_add.csv` into your local SQL instance.
3.  **Power BI Connection:**
    * Open `.pbix` file.
    * Update the Data Source settings to point to your local SQL Server.
    * Refresh to load the latest "Real-time" data.

---

