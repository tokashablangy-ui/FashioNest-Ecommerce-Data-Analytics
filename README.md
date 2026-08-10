# 🛍️ FashioNest

### End-to-End E-Commerce Data Analytics Project

An end-to-end data analytics project designed to transform raw e-commerce data into a centralized analytical solution that supports better business decisions and improves profitability.

The project integrates:

- 🗄️ SQL Server
- 🐍 Python
- 🟠 Orange Data Mining
- 📊 Power BI
- 📚 Data Analysis & Business Intelligence

---

## 📌 Project Overview

**Project Type:** E-Commerce Data Analytics  
**Industry:** Fashion Retail  

### 🎯 Main Goal

Improve profitability and support data-driven decision-making through a complete analytical solution covering database development, data preparation, exploratory analysis, predictive analytics, and business intelligence.

---

## 📂 Full Project Files

All technical project files are organized in Google Drive, including:

- SQL Database Scripts
- Data Loading Scripts
- Analytical SQL Queries
- Database ERD
- Python Notebook
- Orange Data Mining Workflow
- Power BI Project
- Final Project Report

👉 **[Access Full FashioNest Project Files](https://drive.google.com/drive/folders/1bAYFMcxqUKUgsa_afGMQjfno-2gV736a?usp=sharing)**
📝 **[Full Case Study - Notion]([YOUR_NOTION_LINK](https://app.notion.com/p/FashioNest-3a271c52093f80a284b6e8ffbb0693dd?source=copy_link))**
---

## ⚠️ Business Problem

Fashion retail businesses often manage sales, customer, product, and profitability data across different sources, making it difficult to obtain one reliable analytical view of business performance.

The main business challenges include:

- Lack of one centralized analytical system.
- Difficulty monitoring Sales and Profit performance.
- Limited visibility into customer and regional behavior.
- Difficulty identifying loss-making transactions.
- Inconsistent data quality affecting analysis.
- Limited ability to support decisions with predictive insights.

> 💡 The business needed one centralized analytical system to support faster and more accurate decision-making.

---

## 🎯 Business Objectives

The main objectives of the FashioNest analytics project were to:

- Monitor Sales and Profit performance.
- Analyze customer purchasing behavior.
- Compare performance across products and categories.
- Evaluate regional performance.
- Identify loss-making and high-risk transactions.
- Understand the impact of Discount on Profitability.
- Build predictive models to support future analysis.
- Create an interactive dashboard for decision-makers.

> 💡 The goal was not only to analyze historical data, but to transform it into actionable business insight.

---

## 💡 Proposed Solution

An end-to-end data analytics solution was developed to transform raw e-commerce data into reliable and actionable business insights.

The solution combines:

- 🗄️ **SQL Server** for database design, relationships, constraints, and analytical queries.
- 🐍 **Python** for data preparation and exploratory analysis.
- 🟠 **Orange Data Mining** for statistical analysis and predictive modeling.
- 📊 **Power BI** for KPI monitoring and interactive business reporting.

The analytical workflow follows:

**Raw Data → Database → Data Cleaning → EDA → Predictive Analytics → Power BI → Business Insights**

> 💡 The solution transforms raw e-commerce data into insights that support pricing, customer, product, and operational decisions.

---

## 🏗️ System Architecture

The FashioNest solution was designed using a modular architecture to separate the main technical stages of the project.

The architecture consists of:

- **Source Data Layer** for raw e-commerce data.
- **SQL Server Database Layer** for structured storage, relationships, and constraints.
- **Python Analysis Layer** for cleaning, validation, and exploratory analysis.
- **Orange Data Mining Layer** for statistical and predictive analysis.
- **Power BI Layer** for interactive dashboards and business reporting.

### 🔄 Architecture Flow

**Raw Data → SQL Server → Python → Orange Data Mining → Power BI → Business Decisions**

> 💡 Each analytical component plays a specific role while contributing to one integrated decision-support system.

---

## 🗄️ Database Design

A structured relational database was designed in SQL Server to organize the e-commerce data and ensure reliable analytical access.

The database design included:

- Customer data.
- Product and category information.
- Order and transaction data.
- Geographic and regional information.
- Sales, Quantity, Discount, and Profit measures.
- Primary and Foreign Key relationships.
- Data integrity constraints.

The database structure provided a reliable foundation for analytical queries and downstream reporting.

> 💡 The relational database improves data integrity, scalability, and analytical consistency.

---

## 📏 Business Rules

A set of business rules was implemented to ensure that every transaction follows the required operational and analytical standards.

The main rules included:

- Each customer must have a unique identifier.
- Every product must belong to a valid category.
- Each transaction must reference valid customer and product records.
- Sales and Quantity values must follow valid numerical rules.
- Discount values must remain within acceptable ranges.
- Shipping dates must not occur before Order Dates.
- Referential integrity must be maintained between related tables.

> 💡 Business rules transform raw transactional data into reliable information that can support operational and analytical decisions.

---

## 🔐 Data Integrity & Constraints

SQL Server constraints were used to protect the reliability and consistency of the database.

The implemented controls included:

- **Primary Keys** to uniquely identify each record.
- **Foreign Keys** to maintain relationships between tables.
- **NOT NULL Constraints** for required business fields.
- **CHECK Constraints** for numerical and business-rule validation.
- **Data Type Validation** for dates, numerical fields, and categorical values.

These controls reduce the risk of invalid records entering the analytical system.

> 💡 Strong database constraints improve data quality before the data reaches Python, Orange Data Mining, or Power BI.

## 🧹 Data Cleaning

The raw dataset required several cleaning steps before analysis to improve accuracy, consistency, and analytical reliability.

The cleaning process included:

- Detecting and handling missing values.
- Removing exact duplicate records.
- Converting dates and sales-related fields to the correct data types.
- Standardizing inconsistent categorical values.
- Fixing postal code formatting.
- Validating quantities, discounts, and shipping dates.
- Preparing a clean dataset for Python, Orange Data Mining, and Power BI analysis.

> 💡 The cleaning process transformed the raw dataset into a reliable and analysis-ready source.

---

## 🔍 Exploratory Data Analysis

Exploratory Data Analysis was performed to understand distributions, identify patterns, detect unusual values, and discover the main factors affecting business performance.

The analysis focused on:

- Sales and Profit distributions.
- Category and Sub-Category performance.
- Customer purchasing behavior.
- Regional performance.
- Discount impact on Profitability.
- Sales vs. Profit relationships.
- Loss-making transactions.
- High-value transactions and potential outliers.

> 💡 The EDA stage helped identify the most important business patterns before predictive modeling and dashboard development.

---

## 🔮 Predictive Analytics

Orange Data Mining was used to explore predictive relationships within the dataset and evaluate models that could support future business analysis.

The predictive stage included:

- Selecting relevant analytical features.
- Preparing variables for modeling.
- Exploring relationships between business variables.
- Training predictive models.
- Comparing model performance.
- Evaluating prediction quality using appropriate metrics.
- Interpreting the results from a business perspective.

The purpose of this stage was to move beyond descriptive reporting and explore how historical business data could support future decision-making.

> 💡 Predictive analytics extended the project from understanding what happened to exploring what may happen next.

---

## 📊 Power BI Dashboard

An interactive Power BI dashboard was developed to provide decision-makers with a clear and centralized view of business performance.

The dashboard focuses on:

- Total Sales.
- Total Profit.
- Number of Orders.
- Customer performance.
- Product and Category performance.
- Regional performance.
- Discount behavior.
- Profitability trends.
- High-value and loss-making transactions.

Interactive filters and visualizations allow users to explore the data from different business perspectives.

> 💡 The dashboard converts complex analytical results into an accessible decision-support tool.



---
## 💎 Key Business Insights

The analysis revealed several important patterns that can support better business decisions.

Key findings included:

- Sales performance alone does not always indicate strong profitability.
- Some high-sales transactions generate relatively low or negative Profit.
- Discount levels have a noticeable impact on transaction profitability.
- Product categories and sub-categories show different profitability patterns.
- Regional performance varies across Sales and Profit measures.
- A small number of high-value transactions can significantly influence overall business performance.
- Loss-making transactions require closer monitoring to understand their causes.
- Customer and transaction data quality directly affects the reliability of business analysis.

> 💡 The strongest business decisions come from analyzing Sales, Profit, Discount, Customer, Product, and Region together rather than relying on a single KPI.

---

## 🚀 Business Recommendations

Based on the analytical findings, several actions can be considered to improve profitability and decision-making.

Recommended actions include:

- Monitor heavily discounted transactions and review their profitability.
- Prioritize profitable products and categories when planning commercial strategies.
- Investigate products or transactions that generate strong Sales but weak Profit.
- Track regional profitability rather than Sales volume alone.
- Strengthen customer and regional data quality to improve segmentation.
- Monitor loss-making transactions through dedicated dashboard indicators.
- Use historical analytical patterns to support future pricing and promotional decisions.
- Continue integrating predictive analytics into business planning.

> 💡 The project provides a foundation for moving from reactive reporting toward more proactive and data-driven decision-making.

---
## 🛠️ Tools & Technologies

The project combines multiple tools to cover database development, data preparation, analysis, predictive modeling, and business visualization.

- 🗄️ **SQL Server** for database design, relationships, constraints, queries, and data loading.
- 🐍 **Python** for data cleaning and exploratory analysis.
- 🐼 **Pandas and NumPy** for data preparation and numerical operations.
- 📊 **Matplotlib and Seaborn** for analytical visualizations.
- 🟠 **Orange Data Mining** for statistical analysis and predictive modeling.
- 📈 **Power BI** for interactive dashboards and business reporting.
- 📝 **Notion** for professional project documentation and presentation.

> 💡 Each tool was used for a specific stage, creating a complete end-to-end data analytics workflow.

---

## 📁 Project Deliverables

The project includes a complete set of technical and analytical deliverables documenting the full workflow from database design to business insights.

- **SQL Database Script** for creating schemas, tables, relationships, and constraints.
- **Data Loading Script** for inserting project data into SQL Server.
- **Analytical SQL Queries** for answering business questions.
- **ERD Diagram** for visualizing the database structure.
- **Python Notebook** for data cleaning and exploratory data analysis.
- **Orange Workflow** for predictive and statistical analysis.
- **Power BI Dashboard** for interactive business reporting.
- **Final Project Report** documenting the full analysis and recommendations.

---

## ✅ Conclusion

FashioNest demonstrates how an e-commerce dataset can be transformed into a complete decision-support system through database design, data cleaning, exploratory analysis, predictive modeling, and business intelligence.

The project demonstrates:

- End-to-end analytical workflow development.
- Structured relational database implementation.
- Reliable data cleaning and validation.
- Exploratory and predictive analysis.
- Interactive Power BI dashboard development.
- Business-oriented insights and recommendations.
- Integration of multiple analytical tools into one workflow.

> 💡 FashioNest combines technical data analysis with practical business decision support.

---

# 🖼️ Project Visuals

The following visuals highlight the main technical and analytical components of the FashioNest project.

## 🗄️ Database ERD

The Entity Relationship Diagram illustrates the main database tables, relationships, keys, and structural design used in the project.

<img width="1346" height="338" alt="image" src="https://github.com/user-attachments/assets/dd7253f6-b343-443c-9099-43094b08bd09" />


---

## 📊 Power BI Dashboard

The Power BI dashboard provides an interactive view of sales, profitability, customers, products, and regional performance.

### Executive Overview

<img width="1324" height="727" alt="image (14)" src="https://github.com/user-attachments/assets/b5e7397c-8e61-4faf-be0a-9a8362f143f9" />


### Sales by Region

<img width="1311" height="740" alt="image (15)" src="https://github.com/user-attachments/assets/d24e3b16-bfff-4049-9815-7963b059bb76" />



### Profit by Region and Category

<img width="1318" height="605" alt="image (16)" src="https://github.com/user-attachments/assets/0da72d7d-e409-4065-bd2f-f2147321b3a3" />


---

## 🟠 Orange Data Mining Workflow

The Orange workflow was used to explore data distributions, analyze relationships, compare predictive models, and evaluate model performance.

<img width="1346" height="338" alt="image" src="https://github.com/user-attachments/assets/2e7abcee-c1ea-4a0a-84b9-ea44eea52013" />


---

## 🐍 Python Data Analysis

Python was used to explore the cleaned dataset and identify important analytical patterns before advanced modeling and dashboard development.

The analysis focused on:

- Sales distribution.
- Profit distribution.
- Category and Sub-Category comparisons.
- Regional performance.
- Discount vs. Profit analysis.
- Sales vs. Profit relationships.
- Outlier and unusual transaction detection.

> 💡 Python provided the exploratory analytical layer that supported the later Orange Data Mining and Power BI stages.

---

## 👤 Author

**FashioNest — End-to-End E-Commerce Data Analytics Project**

Built as a complete portfolio project demonstrating practical skills in:

**SQL Server | Python | Data Analysis | Predictive Analytics | Orange Data Mining | Power BI | Business Intelligence**
