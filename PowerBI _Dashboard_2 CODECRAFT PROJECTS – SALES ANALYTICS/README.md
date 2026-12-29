
# 📊 CodeCraft Projects – Sales Analytics Dashboard

A professional **Power BI Sales Analytics Dashboard** designed to analyze sales performance, project demand, student activity, and order trends for CodeCraft Projects.

## 🚀 Project Overview

The CodeCraft Projects Sales Analytics Dashboard transforms raw order data into meaningful business insights through interactive visualizations, KPI cards, charts, and slicers.

It helps understand sales performance, identify popular academic projects, track order status, and analyze customer preferences.

## 🎯 Objectives

- Monitor overall sales performance.
- Analyze monthly sales trends.
- Identify top-selling projects.
- Understand category-wise sales distribution.
- Analyze technology-wise sales.
- Track order status and student activity.
- Explore data using interactive slicers.

## 🛠️ Tools & Technologies

- **Power BI Desktop** – Dashboard development
- **Microsoft Excel / CSV** – Dataset
- **Power Query** – Data cleaning and transformation
- **DAX** – Measures and calculations
- **Data Modeling** – Relationships and date table

## 📂 Dataset Information

The project uses a dataset containing **3,000 order records** across 50 academic projects.

| Column | Description |
|---|---|
| Order_ID | Unique order identifier |
| Order_Date | Date of order |
| Student_ID | Unique student identifier |
| Student_Name | Student name |
| Project_Name | Academic project name |
| Category | Project category |
| Technology | Technologies used |
| Order_Status | Order status |
| Payment_Method | Payment method |
| Order_Amount_INR | Order amount in INR |
| Rating | Student rating |

## 📈 Dashboard Features

### 1. KPI Cards
- Total Sales
- Total Orders
- Total Students
- Average Rating

### 2. Sales Analysis
- Monthly Sales Trend
- Sales by Category
- Top 10 Projects by Sales
- Sales by Technology

### 3. Order Analysis
- Order Status Distribution
- Recent Orders Details

### 4. Interactive Slicers
- Year
- Category
- Payment Method

All slicers provide interactive filtering across the dashboard visuals.

## 🧮 DAX Measures

Some of the key DAX measures used in this project:

**Total Sales**
```dax
Total Sales =
CALCULATE(
    SUM(Orders[Order_Amount_INR]),
    Orders[Order_Status] = "Completed"
)
```

**Total Orders**
```dax
Total Orders =
DISTINCTCOUNT(Orders[Order_ID])
```

**Total Students**
```dax
Total Students =
DISTINCTCOUNT(Orders[Student_ID])
```

**Average Rating**
```dax
Average Rating =
AVERAGE(Orders[Rating])
```

**Completion Rate**
```dax
Completion Rate =
DIVIDE(
    [Total Orders Completed],
    [Total Orders],
    0
)
```

## 📷 Dashboard Preview

Add your Power BI dashboard screenshot here:

```markdown
![CodeCraft Sales Dashboard](screenshots/dashboard-preview.png)
```

## 📁 Project Structure

```text
CodeCraft-Sales-Dashboard/
│
├── Dataset/
│   └── CodeCraft_Orders_Dataset.csv
│
├── Dashboard/
│   └── CodeCraft_Sales_Dashboard.pbix
│
├── Screenshots/
│   └── dashboard-preview.png
│
└── README.md
```

## 💡 Key Insights

This dashboard helps identify:

- Overall completed sales performance.
- Monthly sales growth and trends.
- High-performing academic project categories.
- Top 10 projects based on sales.
- Order completion and other order statuses.
- Student purchasing patterns.

## ▶️ How to Use

1. Clone or download this repository.
2. Download and install Power BI Desktop.
3. Open the `.pbix` file.
4. If required, update the dataset source path.
5. Refresh the data.
6. Explore the dashboard using interactive slicers.

## 👨‍💻 Author

**Dnyandip Nehete**

MCA Graduate | Aspiring MERN Stack Developer | Data Analytics Enthusiast

- GitHub: [@dnehete03](https://github.com/dnehete03)
- LinkedIn: [Dnyandip Nehete](https://www.linkedin.com/in/dnyandipnehete/)

---

⭐ If you find this project useful, consider giving this repository a star!

**Build • Learn • Grow | CodeCraft Projects**
