# UniversalMart-InventoryManagementControl

## 
A full-stack enterprise resource planning (ERP) "lite" system designed to automate the retail lifecycle. This project features a robust T-SQL backend with advanced security and a Python-based administrative interface.

``` mermaid

graph LR
    User((Customer/Admin)) -->|Input Data| GUI[Python GUI Interface]
    
    subgraph Logic_Processing [System Modules]
        GUI -->|Order Requests| Orders[Order Processing]
        GUI -->|Update Stock| Inventory[Inventory Management]
        GUI -->|Apply Code| Discounts[Discount Management]
    end

    subgraph Database [SQL Server Backend]
        Orders -->|Stored Procedures| SQL[(UniversalMart DB)]
        Inventory -->|Triggers| SQL
        Discounts -->|Functions| SQL
        SQL -->|Encrypted Data| Security[Data Encryption Layer]
    end

    subgraph Analytics [Business Intelligence]
        SQL -->|Raw Data| PowerBI[Power BI Dashboard]
        PowerBI -->|Insights| User
    end

    style GUI fill:#3776ab,color:#fff
    style SQL fill:#CC2927,color:#fff
    style PowerBI fill:#f2c811,color:#000

```
## 🛠️ Technical Tech Stack

    Database: Microsoft SQL Server (T-SQL)

    Frontend: Python (Tkinter/GUI)

    Analytics: Power BI (DAX)

    Security: T-SQL Encryption Functions

## 🏗️ Technical Highlights
## 1. Advanced T-SQL Logic

The backend is not just storage; it is an active logic engine:

    Encrypted Data Handling: Implemented encryption functions and triggers to secure sensitive customer information at the database level.

    Automated Inventory: Triggers manage real-time stock levels, ensuring data integrity across orders and returns.

    Optimized Procedures: Stored procedures handle complex billing, bulk orders, and dynamic discount calculations.

## 2. Full-Stack Integration

    Python GUI: A dedicated interface (gui.py) allows administrators to interact with the SQL backend without writing queries.

    BI Visualization: Includes a Power BI report (P4_Visualization.pbix) for real-time tracking of sales trends and stock health.

## 📂Repository Structure

    P4_Create_Table.sql: Core database schema and relationships.

    Encryption Function Trigger Views Procedure.sql: Advanced database logic and security layer.

    gui.py: Python-based administrative control panel.

    P4_Visualization.pbix: Power BI data visualization suite.

## 🚀Setup & Installation

    Database: Execute the SQL scripts in SQL Server Management Studio (SSMS) to initialize the schema and logic.

    Environment: Install required Python drivers (e.g., pyodbc).

    Application: Configure the connection string in gui.py and execute the script.

## Database Schema Overview

The database is structured to maintain referential integrity while supporting complex retail workflows.

    Customer Core: Centralizes contact information and acts as the parent for transaction and feedback data.

    Inventory & Products: Tracks product specifications (SKU, size, color) and real-time stock levels.

    Order Lifecycle: Connects customers to inventory through automated entry and status tracking.

    Financials & Logistics: Manages the link between specific orders, their delivery status, and generated billing invoices.
The Universal Mart E-commerce Management System empowers businesses to optimize operations, enhance customer experience, and drive sales, ensuring smooth, scalable, and efficient management of modern e-commerce activities.

