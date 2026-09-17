# SQL Employee Database

A relational database project demonstrating **database schema design, relational modeling, and SQL-based workforce analysis** using a simulated employee dataset.

## Overview

This project models a simplified employee management system using related tables for employees, departments, jobs, assignments, and salaries.

The database was designed to demonstrate how structured relational data can be queried to answer common workforce and organizational questions.

## Database Architecture

The database contains five primary tables:

* 👤 **Employees** — employee-level information
* 🏢 **Departments** — organizational departments
* 💼 **Jobs** — job and position information
* 🔗 **Employee Assignment** — employee-to-job and department relationships
* 💰 **Salaries** — employee compensation data

<img width="2379" height="152" alt="mermaid-diagram (19)" src="https://github.com/user-attachments/assets/d3577a94-bd46-46ba-a9b5-02e4160375c8" />


## Data Flow

```mermaid
flowchart LR
    A["👤 Employees"]
    B["🏢 Departments"]
    C["💼 Jobs"]
    D["🔗 Employee Assignment"]
    E["💰 Salaries"]

    A --> D
    B --> D
    C --> D
    A --> E

    D --> F["🗄️ Relational Database"]
    E --> F

    F --> G["🔎 SQL Queries"]
    G --> H["📊 Workforce Insights"]

    style A fill:#0969da,color:#fff,stroke:#0969da
    style B fill:#ddf4ff,stroke:#0969da
    style C fill:#ddf4ff,stroke:#0969da
    style D fill:#8250df,color:#fff,stroke:#8250df
    style E fill:#ddf4ff,stroke:#0969da
    style F fill:#8250df,color:#fff,stroke:#8250df
    style G fill:#fff8c5,stroke:#bf8700
    style H fill:#1a7f37,color:#fff,stroke:#1a7f37
```

## SQL Analysis

The database supports queries involving:

* 🔗 Multi-table `JOIN` operations
* 📊 Aggregations and grouped analysis
* 🔎 Filtering and conditional queries
* 💰 Salary analysis
* 🏢 Department-level analysis
* 👥 Employee and job analysis
* 📈 Workforce metrics

Example analytical questions include:

* What is the average salary by department?
* How many employees work in each department?
* Which jobs have the highest average compensation?
* How are employees distributed across departments and roles?
* Which employees are associated with specific job assignments?

## Project Objectives

* Design a normalized relational database
* Define relationships between entities
* Populate tables with structured sample data
* Practice SQL joins, filtering, and aggregations
* Analyze simulated workforce data
* Demonstrate practical SQL problem-solving

## Technology

* **SQL**
* **Relational Database Design**
* **Database Schema Modeling**
* **JOINs & Aggregations**
* **Data Analysis**
