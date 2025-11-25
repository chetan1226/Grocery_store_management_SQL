# Grocery Store Management Analysis 🛒📊

## 📌 Project Overview
This project demonstrates a **Relational Database Management System (RDBMS)** designed for a grocery store. [cite_start]The goal was to replace manual, unstructured data handling (spreadsheets) with a structured SQL database to improve operational efficiency, data accuracy, and business insights [cite: 62-65].

The project involves **Data Modeling (ER Diagram)**, **Database Normalization**, and **Advanced SQL Querying** to solve critical business problems related to inventory, sales trends, and customer behavior.

## 📊 Entity Relationship (ER) Diagram
Below is the data model designed for the store, featuring a **Star Schema** architecture with 7 relational tables.

![ER Diagram](ER_Grocery.png)

## 📂 Project Structure
- **`SQL_Project.sql`**: The core SQL script containing database schema creation and 24 analytical queries.
- **`ER_Grocery.png`**: The Entity Relationship Diagram visualizing the database schema.
- **`Dataset/`**: Raw CSV files used to populate the database (Customers, Orders, Products, Suppliers, etc.).
- **`Presentation/`**: A PowerPoint presentation summarizing the problem statement and key findings.

## 🗂️ Database Schema
The database consists of 7 relational tables:
- [cite_start]**`Products`** & **`Categories`**: Manage inventory and classifications [cite: 26-28, 41-46].
- [cite_start]**`Suppliers`**: Tracks vendor information and supply chain links [cite: 7-9].
- [cite_start]**`Customers`**: Stores customer demographics and addresses [cite: 11-14].
- [cite_start]**`Store_Employees`**: Tracks staff performance and hiring dates [cite: 21-22].
- [cite_start]**`Orders`** & **`OrderDetails`**: Transactional tables linking customers, employees, and products [cite: 19-20].

## 🔍 Key Insights & Analysis
Using complex SQL queries (Joins, Aggregations, Subqueries, CTEs), this project answers questions such as:

1.  **Sales Performance**: 
    * [cite_start]**Top Product:** "Hand Sanitizer" generated the highest revenue (~27k), followed by Biscuits[cite: 151].
    * [cite_start]**Sales Trends:** Weekdays generate significantly higher revenue (~390k) compared to weekends (~160k)[cite: 216].
2.  **Supplier Analysis**: 
    * [cite_start]Supplier "Aarya" provides the highest variety of products (18 items) and contributes the most to total sales revenue[cite: 229, 248].
3.  **Employee Performance**: 
    * [cite_start]**Diya Sharma** handled the highest number of orders (38)[cite: 264].
    * [cite_start]**Aditya Singh** processed the highest total sales value (~79k)[cite: 269].
4.  **Customer Behavior**: 
    * [cite_start]Identified top spending customers and analyzed purchase frequency[cite: 111].

## 🛠️ Tech Stack
- **Database**: MySQL
- **Concepts**: ER Diagrams, Normalization, Joins, Window Functions, Aggregate Functions, CASE statements.

## 🚀 How to Use
1.  Clone this repository.
2.  Import the CSV files from the `Dataset` folder into your SQL database.
3.  Run the `SQL_Project.sql` script to recreate the schema and analysis.