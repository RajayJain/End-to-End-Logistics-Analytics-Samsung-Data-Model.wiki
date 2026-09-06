# 📖 Samsung Supply Chain & Logistics Dashboard - Wiki

Welcome to the official Wiki for the **End-to-End Logistics Analytics: Samsung Data Model** project. This documentation provides an in-depth look at the data architecture, table structures, and analytical logic driving the dashboard.

![Dashboard Glimpse](https://github.com/RajayJain/End-to-End-Logistics-Analytics-Samsung-Data-Model/blob/ebf87093b6e5a87c450a59a3b192935b653243a6/Images/Screenshot%202026-07-24%20103431.png)

## 📑 Table of Contents
1. [System Architecture & ETL](#1-system-architecture--etl)
2. [Data Dictionary (Star Schema)](#2-data-dictionary-star-schema)
3. [Key DAX Measures](#3-key-dax-measures)
4. [Deployment & Maintenance](#4-deployment--maintenance)

---

## 1. System Architecture & ETL

This project utilizes a **Star Schema** data model, optimizing query performance and simplifying the calculation of DAX measures. 

### Data Pipeline
*   **Extraction:** Raw operational data is currently stored in static `.csv` files within the `/data` directory. 
*   **Transformation:** Data types, column renaming, and missing value treatments are handled via Power Query within Power BI. 
    > **Developer Note:** While Power Query handles basic transformations, you can also easily incorporate Python and the Pandas library into your workflow for more advanced data manipulation and exploratory data analysis prior to importing.
*   **Loading:** The transformed tables are loaded into the Power BI Data Model, where 1-to-Many (`1:M`) relationships are established between the Dimension tables and the central Fact tables.

If you eventually scale this project by migrating the backend from CSVs to a relational database, you can leverage complex SQL queries, clauses, and indexing to handle the database management and feed the data directly into Power BI via DirectQuery.

---

## 2. Data Dictionary (Star Schema)

The data model is segmented into descriptive **Dimension** tables and quantitative **Fact** tables.

### 📏 Dimension Tables (Lookup Tables)
These tables provide the context—the *who, what, where, and when*.

| Table Name | Description | Key Fields |
| :--- | :--- | :--- |
| `dim_customer` | Client details and purchasing platforms. | `CustomerID`, `CustomerName`, `Platform` |
| `dim_date` | Continuous calendar for time intelligence. | `Date`, `Year`, `Quarter`, `Month`, `Day` |
| `dim_facility` | Warehouse and manufacturing locations. | `FacilityID`, `FacilityName`, `Region`, `Capacity` |
| `dim_product` | Product hierarchy and categorizations. | `ProductID`, `Category`, `ModelName` (e.g., Samsung Galaxy S25 Ultra) |
| `dim_supplier` | Supplier contact and geographical details. | `SupplierID`, `SupplierName`, `Country`, `Contact` |

### 🔢 Fact Tables (Data Tables)
These tables store the transactional events and numerical measurements.

| Table Name | Description | Key Fields |
| :--- | :--- | :--- |
| `fact_inventory` | Daily stock levels and valuations. | `Date`, `ProductID`, `FacilityID`, `StockLevel`, `InventoryValue` |
| `fact_procurement` | Purchase orders and supplier lead times. | `OrderID`, `SupplierID`, `OrderDate`, `LeadTimeDays` |
| `fact_production` | Assembly line outputs and defect rates. | `BatchID`, `ProductID`, `UnitsProduced`, `DefectCount` |
| `fact_sales` | Financial records and delivery statuses. | `InvoiceID`, `CustomerID`, `Revenue`, `Profit`, `DeliveryStatus` |

---

## 3. Key DAX Measures

The dashboard relies on several calculated measures to generate dynamic insights. Below is the logic for some of the core KPIs.

**Total Profit Margin**
Calculates the profitability ratio across the supply chain.
```dax
Profit Margin % = 
DIVIDE(
    SUM(fact_sales[Profit]), 
    SUM(fact_sales[Revenue]), 
    0
)
```

**Perfect Order Percentage**
A logistical metric that evaluates how many orders were delivered on time, in full, and without defects.
```dax
Perfect Order % = 
VAR TotalOrders = COUNTROWS(fact_sales)
VAR PerfectOrders = 
    CALCULATE(
        COUNTROWS(fact_sales),
        fact_sales[DeliveryStatus] = "Delivered",
        fact_production[DefectCount] = 0
    )
RETURN
DIVIDE(PerfectOrders, TotalOrders, 0)
```

**Average Supplier Lead Time**
Determines the historical reliability of supply partners.
```dax
Avg Lead Time = 
AVERAGE(fact_procurement[LeadTimeDays])
```

---

## 4. Deployment & Maintenance

### Local Setup
1. Clone the repository.
2. Ensure the `/data` folder containing the CSVs is located in the same directory as the `.pbix` file.
3. Open `Samsung_Dash.pbix`.
4. In Power BI, go to **Home > Transform Data > Data Source Settings** and update the root file path to match your local machine.
5. Click **Refresh**.

## 5. Future Scope
This project lays a strong foundation, but there is always room for enhancement. Future iterations may include:

1. **Real-Time Data Integration:** Transitioning from static CSVs to a SQL Server database utilizing DirectQuery for near real-time logistics tracking.
2. **Predictive Analytics:** Integrating a Python/Machine Learning model to forecast inventory stockouts based on historical lead times and seasonal demand spikes.
3. **Row-Level Security (RLS):** Implementing RLS so regional supply chain managers only see data pertaining to their specific territories or facilities.
4. **Drill-Through Pages:** Adding granular drill-through reports to investigate specific delayed shipments down to the individual order ID level.

## 6. Conclusion  
The **Samsung Supply Chain & Logistics Dashboard** serves as a powerful testament to the value of data integration and visualization in modern supply chain management. By transforming raw, siloed CSV datasets into an interactive and cohesive Star Schema model, this project successfully bridges the gap between procurement, inventory, logistics, and sales. 

Through this dashboard, stakeholders can immediately see the broader financial picture—such as generating **$48.56M in Total Profit** at a healthy **27.44% margin**—while simultaneously drilling down into operational realities. It highlights critical bottlenecks, like the **87 carrier delays** experienced with Maersk, and tracks the **12-day average lead time** across top-tier suppliers. More importantly, it empowers decision-makers to safeguard the **160K inventory value** and push the current **75% Perfect Order rate** even higher across all 8K total shipments.

Whether you are here to explore the data architecture, review the DAX implementations, or simply interact with the business intelligence visualizations, this repository demonstrates how data-driven strategies can streamline complex logistical networks.

---

*If you found this analysis insightful, please consider giving this repository a ⭐!*