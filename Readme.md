# 🚲 BikeStores Sales & Performance Dashboard

Welcome to the **BikeStores Sales Analytics & Performance Dashboard** project! 🚀  
This project delivers a comprehensive, interactive business intelligence dashboard built in **Microsoft Excel** using **Power Pivot**, **Data Modeling**, and dynamic **Pivot Charts**. It offers store managers and business leaders real-time visibility into sales revenue, inventory distribution, brand performance, customer purchase patterns, and quarterly growth trends.

---

## 📊 Executive Summary & Key KPIs

Across three years of sales transactions (2016 – 2018) across multiple store locations, the dashboard consolidates key high-level metrics:

| Metric | Value | Description |
| :--- | :--- | :--- |
| 💰 **Total Sales Revenue** | **$8,578,988.88** | Total revenue generated across all completed transactions |
| 📦 **Total Units Sold** | **7,078 units** | Total quantity of bicycles sold |
| 👥 **Total Customers** | **1,445** | Unique customer accounts served across all stores |
| 🏪 **Store Network** | **3 Locations** | Baldwin Bikes, Santa Cruz Bikes, and Rowlett Bikes |

---

## 📷 Dashboard & Data Model Previews

### 1. Executive Sales Dashboard
The main reporting interface provides a single-pane-of-glass view of financial and operational performance, complete with interactive slicers and timelines for on-the-fly drill-downs.

![BikeStores Executive Dashboard](Screenshot/Dashboard.jpeg)

---

### 2. Power Pivot Data Model & Relationships
The relational schema built inside Excel Power Pivot integrates 9 relational tables into an optimized star/snowflake schema with 1-to-many lookup relationships.

![Power Pivot Manage Relationships](Screenshot/DataModel.png)

---

## 🏗️ Data Architecture & Relational Schema

The data model connects sales transaction records, inventory stocks, products, and organizational hierarchy (customers, staff, stores) seamlessly through foreign-key relationships.

### 🔗 Active Relationships (Excel Power Pivot)

| Status | Source Table (Foreign Key) | Related Lookup Table (Primary Key) | Cardinality | Purpose |
| :---: | :--- | :--- | :---: | :--- |
| **Active** | `Order_items (order_id)` | `Orders (order_id)` | Many-to-One (`* : 1`) | Connects line-item sales to parent order header |
| **Active** | `Order_items (product_id)` | `Products (product_id)` | Many-to-One (`* : 1`) | Links purchased items to product details |
| **Active** | `Orders (customer_id)` | `Customers (customer_id)` | Many-to-One (`* : 1`) | Associates orders with customer demographics |
| **Active** | `Orders (staff_id)` | `Staffs (staff_id)` | Many-to-One (`* : 1`) | Tracks sales rep performance |
| **Active** | `Orders (store_id)` | `Stores (store_id)` | Many-to-One (`* : 1`) | Maps orders to store location |
| **Active** | `Products (brand_id)` | `Brand (brand_id)` | Many-to-One (`* : 1`) | Groups products by manufacturer brand |
| **Active** | `Products (category_id)` | `Category (category_id)` | Many-to-One (`* : 1`) | Groups products by bicycle classification |
| **Active** | `Stock (product_id)` | `Products (product_id)` | Many-to-One (`* : 1`) | Tracks current inventory per product |
| **Active** | `Stock (store_id)` | `Stores (store_id)` | Many-to-One (`* : 1`) | Tracks on-hand stock quantities per branch |

---

### 📐 Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    Brand ||--o{ Products : "brand_id"
    Category ||--o{ Products : "category_id"
    Products ||--o{ Order_items : "product_id"
    Products ||--o{ Stock : "product_id"
    Stores ||--o{ Orders : "store_id"
    Stores ||--o{ Stock : "store_id"
    Staffs ||--o{ Orders : "staff_id"
    Customers ||--o{ Orders : "customer_id"
    Orders ||--o{ Order_items : "order_id"

    Brand {
        int brand_id PK
        string brand_name
    }
    Category {
        int category_id PK
        string category_name
    }
    Products {
        int product_id PK
        string product_name
        int brand_id FK
        int category_id FK
        int model_year
        decimal list_price
    }
    Stock {
        int store_id FK
        int product_id FK
        int quantity
    }
    Stores {
        int store_id PK
        string store_name
        string phone
        string email
        string street
        string city
        string state
        string zip_code
    }
    Staffs {
        int staff_id PK
        string first_name
        string last_name
        string email
        string phone
        int active
        int store_id FK
        int manager_id
    }
    Customers {
        int customer_id PK
        string first_name
        string last_name
        string phone
        string email
        string street
        string city
        string state
        string zip_code
    }
    Orders {
        int order_id PK
        int customer_id FK
        int order_status
        date order_date
        date required_date
        date shipped_date
        int store_id FK
        int staff_id FK
    }
    Order_items {
        int order_id FK
        int item_id
        int product_id FK
        int quantity
        decimal list_price
        decimal discount
        decimal Sales
    }
```

---

## 📈 Key Dashboard Insights & Visualizations

1. **Category Performance (Horizontal Bar Chart)**:
   * **Mountain Bikes** is the top-grossing category, driving **$3,030,775.71** (~35.3% of total sales).
   * **Road Bikes** follows with **$1,852,555.60** (~21.6%).
   * **Cruisers Bicycles** ($1.11M) and **Electric Bikes** ($1.02M) form the mid-tier revenue drivers.
   * **Cyclocross**, **Comfort**, and **Children Bicycles** comprise the remaining niche segments.

2. **Brand Contribution (Donut / Pie Chart)**:
   * **Trek** overwhelmingly dominates product sales with **$5,129,381.61** (~59.8% market share).
   * **Electra** ($1.34M) and **Surly** ($1.06M) represent strong secondary brands.
   * Other brands including Sun Bicycles, Haro, Heller, Pure Cycles, and Ritchey complete the portfolio.

3. **Multi-Year Trend Analysis (Quarterly Combo Chart)**:
   * **2016**: Consistent sales volume, generating ~$2.71M across Q1–Q4.
   * **2017**: Rapid sales growth peak, exceeding ~$3.84M with consistent quarterly sales around ~$900K – $1.01M.
   * **2018**: Strong early momentum in Q1 ($1.06M) and Q2 ($909K) before year-end inventory consolidation.

4. **Top Customers Leaderboard (Table Matrix)**:
   * Ranks the highest-spending customers by cumulative revenue, purchase volume, and order frequency (led by Sharyn with $41.5K, Ashanti with $38.6K, and Pamelia with $37.8K).

5. **Interactive Controls**:
   * **Brand Name Slicer**: Multi-select filter to isolate individual bike manufacturers.
   * **Category Name Slicer**: Drill down into specific bike categories.
   * **City Slicer**: Filter by customer city to uncover regional sales dynamics.
   * **Order Date Timeline**: Interactive Excel Timeline slider to filter by year, quarter, or month.

---

## 📂 Repository Structure

```
BikeStores/
├── Data/                               # Source CSV datasets
│   ├── production.brands.csv           # Brand details
│   ├── production.categories.csv       # Category lookup
│   ├── production.products.csv         # Product catalog and list prices
│   ├── production.stocks.csv           # Store inventory levels
│   ├── sales.customers.csv             # Customer contact & demographic details
│   ├── sales.orders.csv                # Order headers and shipping dates
│   ├── sales.order_items.csv           # Line item details and pricing
│   ├── sales.staffs.csv                # Employee & manager details
│   └── sales.stores.csv                # Store location details
│
├── Screenshot/                         # Visual documentation & previews
│   ├── Dashboard.jpeg                  # High-resolution screenshot of the Excel dashboard
│   └── DataModel.png                   # Power Pivot relationship diagram / schema
│
├── BikeStoreReport.xlsx                # Interactive Excel workbook with Data Model & Dashboard
└── Readme.md                           # Comprehensive project documentation
```

---

## 🛠️ How to Open & Explore the Dashboard

1. **Prerequisites**:
   * Microsoft Excel 2016, 2019, 2021, or Microsoft 365 (desktop edition recommended).
   * Power Pivot add-in enabled (standard in modern Excel editions under `Data` > `Manage Data Model` or the `Power Pivot` tab).

2. **Steps**:
   1. Clone or download this repository to your local machine.
   2. Open [BikeStoreReport.xlsx](BikeStoreReport.xlsx).
   3. Navigate to **Sheet2** to view and interact with the primary **Sales Dashboard**.
   4. Navigate to **Sheet1** to explore the underlying Pivot Tables and metric summaries.
   5. To view the relational schema, navigate to the **Power Pivot** or **Data** tab on the ribbon and click **Manage** (or **Data Model**).

---

## 🌟 About Me

Hi there! I'm **Shubham Singh**, an IT professional and Data Analyst passionate about data modeling, business intelligence, and transforming complex raw data into actionable decision-making tools.

---

## 📞 Contact Me

Feel free to reach out if you have any questions, suggestions, or would like to collaborate!

* 📧 **Email:** [iatco5h@gmail.com](mailto:iatco5h@gmail.com)
* 📱 **Phone:** +91 9520132466
* 💼 **LinkedIn:** [linkedin.com/in/shubham-singh-64827a228](https://www.linkedin.com/in/shubham-singh-64827a228/)
* 🐙 **GitHub:** [github.com/Shubham496](https://github.com/Shubham496)

---

## 📜 License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT). You are free to use, modify, and share this project for academic, learning, or analytical portfolio purposes.
