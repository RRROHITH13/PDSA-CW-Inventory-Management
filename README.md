Inventory Management System with Demand Forecasting

PDSA Coursework - HDSE Batch

Project Overview
This Java-based Inventory Management System implements various data structures and algorithms for efficient inventory control, demand forecasting, and business operations. Developed as an individual project for the Programming Data Structures and Algorithms module.

Student Information
- Name: Rohith
- Module: Programming Data Structures and Algorithms - I

Data Structures Implemented
- Arrays/Lists - For storing and managing product inventory
- Hash Tables - For efficient product lookup and retrieval
- Trees - For hierarchical data organization and categorization
- Graphs - For modeling supplier relationships and logistics
- Queues - For processing customer orders systematically

Algorithms Used
1. Sorting Algorithms - QuickSort/MergeSort for product categorization and sales reporting
2. Search Algorithms - Binary Search for efficient product retrieval
3. Shortest Path Algorithms - Dijkstra's algorithm for optimal supplier routing
4. Demand Forecasting Algorithms - Linear regression and time series analysis for inventory prediction
5. Complexity Analysis - Big O notation for algorithm optimization

 Features Implemented
- User Authentication System
- Product Management (Add, Update, Delete)
- Inventory Tracking with Real-time Updates
- Sales Processing and History
- Customer Management
- Supplier Management
- Demand Forecasting using historical data
- Reorder Recommendations
- Low Stock Alerts

### New Functionalities Added
1. Intelligent Demand Forecasting
   - Algorithm: Linear Regression with Moving Averages
   - Purpose: Predicts future product demand based on historical sales data
   - Data Structure: Arrays for storing time-series data

2. Optimal Reorder Point Calculation
   - Algorithm: Economic Order Quantity (EOQ) with Safety Stock
   - Purpose: Automatically calculates when and how much to reorder
   - Data Structure: Hash Tables for quick inventory level access

 Technical Specifications
- Programming Language: Java
- IDE: NetBeans
- Database: MySQL
- Architecture: MVC (Model-View-Controller)
- Version Control: Git with GitHub

 How to Run
1. Clone repository: `git clone https://github.com/RRROHITH13/PDSA-CW-Inventory-Management.git`
2. Open project in NetBeans IDE
3. Configure database connection in `DB/DB.java`
4. Build and run the project
5. Use default credentials or register new account

 Project Structure
 src/
├── EAD_APP/
│ ├── LoginPage.java
│ ├── Home.java
│ ├── Products.java
│ ├── Sales.java
│ ├── Customer.java
│ ├── Supplier.java
│ ├── CurrentStock.java
│ ├── DemandForecastFrame.java
│ └── DemandForecaster.java
├── DB/
│ └── DB.java
└── Image/
└── Test.JPG

