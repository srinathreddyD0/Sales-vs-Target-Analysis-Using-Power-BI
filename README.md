# 📊 Sales vs Target Analysis Using Power BI

## 🎯 Project Objective
To analyze and compare actual sales with sales targets across different categories and months using Power BI.

## 🛠️ Tools Used
- 📊 Power BI
- 📐 DAX
- 🔄 Power Query
- 📁 Microsoft Excel

## 📌 Key Activities
- Created DAX measures to calculate Total Actual Sales and Sales Target.
- Created Card visuals to display total sales and sales targets.
- Built a Matrix visual to compare actual sales with targets.
- Analyzed monthly sales performance across different categories.
- Created a Table visual to display minimum sales targets by category.
- Applied currency formatting and subtotals for better presentation.

## 📐 DAX Measures

**Actual Sales**
```dax
Actual Sales = SUM('Order Details_'[Amount])
```

**Sales Target**
```dax
Sales Target = SUM('Sales target_'[Target])
```
**Minimum Target**
```dax
Minimum Target = MIN('Sales target_'[Target])
```

📊 Visualizations
- Card Visual – Total Sales Amount
- Card Visual – Total Sales Target
- Table Visual – Minimum Target by Category
- Matrix Visual – Actual Sales vs Sales Target by Category and Month
📈 Outcome
Developed a sales analysis report to compare actual sales against targets, understand monthly sales trends, and evaluate category-wise sales performance.
💡 Skills Demonstrated
- Data Transformation
- Data Modeling
- DAX Calculations
- Data Visualization
- Sales Performance Analysis
