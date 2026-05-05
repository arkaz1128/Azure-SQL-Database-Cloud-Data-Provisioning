# Project 8 – Cloud Database Provisioning and SQL Querying with Azure SQL and Azure Data Studio

![Azure](https://img.shields.io/badge/Microsoft-Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![SQL](https://img.shields.io/badge/Language-SQL-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Domain](https://img.shields.io/badge/Domain-Cloud%20Database%20%7C%20SQL%20%7C%20Azure%20%7C%20Network%20Security-blueviolet)

---

## Overview

This project demonstrates the provisioning, configuration, and querying of a fully managed cloud-hosted SQL database on **Microsoft Azure**. Starting from scratch in the Azure Portal, a serverless Azure SQL Database was deployed, firewall rules were configured to restrict access by IP, a connection was established through **Azure Data Studio**, and a sample employee dataset was built and queried using DDL and DML SQL commands. Three query types were executed and verified — a filtered SELECT, an aggregate query, and a JOIN across two tables.

---

## Environment

| Tool | Purpose |
|------|---------|
| Microsoft Azure Portal | Cloud resource provisioning and firewall configuration |
| Azure SQL Database (Serverless) | Fully managed cloud-hosted relational database |
| Azure Data Studio | SQL query editor and database connection client |
| SQL (DDL/DML) | Table creation, data insertion, and query execution |
| GitHub | Documentation, SQL scripts, and version control |

---

## Database Design

### Employees Table

| Column | Data Type | Description |
|--------|-----------|-------------|
| ID | INT (Primary Key) | Unique employee identifier |
| Name | NVARCHAR(50) | Employee full name |
| Dept | NVARCHAR(50) | Department name |
| Salary | DECIMAL(10,2) | Annual salary |

### Departments / Managers Table

| Column | Data Type | Description |
|--------|-----------|-------------|
| Dept | NVARCHAR(50) | Department name |
| Manager | NVARCHAR(50) | Department manager name |

---

## Build Walkthrough

---

### 🟡 Step 1 — Configured Firewall Rules on Azure SQL Server

After deploying the Azure SQL Server and VaultBridgeDB database, navigated to the SQL Server resource > Security > Networking. Set Public network access to Selected networks and added a firewall rule for the client IP address (68.173.244.188) to allow connections from Azure Data Studio. Confirmed the rule was saved with the correct Start and End IPv4 address.

**Firewall Rule Applied:**
- Rule Name: ClientIPAddress_2026-5-5_11-26-39
- Start IPv4: 68.173.244.188
- End IPv4: 68.173.244.188
- Public Access: Selected networks only

![SQL Server Firewall Config](sql-server-firewall-config.png)
*vaultbridge-sql-server Networking — firewall rule added for client IP, Selected networks access confirmed*

---

### 🔵 Step 2 — Created Employees Table and Inserted Data

Connected to vaultbridge-sql-server in Azure Data Studio and opened a new query window. Created the Employees table with ID, Name, Dept, and Salary columns. Inserted 10 rows of test employee data across four departments — Security, Engineering, HR, and Finance. Query executed successfully with 10 rows affected confirmed in the Messages panel.

**SQL Used:**
```sql
CREATE TABLE Employees (
    ID INT PRIMARY KEY,
    Name NVARCHAR(50),
    Dept NVARCHAR(50),
    Salary DECIMAL(10,2)
);

INSERT INTO Employees VALUES
(1, 'Marcus Reid', 'Security', 95000),
(2, 'Priya Nair', 'Engineering', 110000),
(3, 'Jordan Cole', 'HR', 72000),
(4, 'Samantha Wu', 'Finance', 88000),
(5, 'Derek Banks', 'Security', 97000),
(6, 'Alicia Torres', 'Engineering', 115000),
(7, 'Nathan Fox', 'HR', 69000),
(8, 'Keisha Brown', 'Finance', 91000),
(9, 'Tyler Shaw', 'Security', 93000),
(10, 'Maya Patel', 'Engineering', 108000);
```

![SQL Table Creation and Insert](sql-table-creation-insert.png)
*Azure Data Studio — Employees table created and 10 rows inserted, 10 rows affected confirmed*

---

### 🔵 Step 3 — Verified Table Data in Azure Data Studio

Opened the dbo.Employees table in Azure Data Studio table viewer to confirm all 10 rows were correctly stored. All employee records visible with correct Name, Dept, and Salary values across all four departments.

![SQL Table Data View](sql-table-data-view.png)
*dbo.Employees table view — all 10 employee records confirmed with correct department and salary values*

---

### 🟠 Step 4 — Ran Filtered SELECT Query (WHERE Clause)

Wrote and executed a SELECT query filtering employees by department to return only Security department employees. Query returned 3 results — Marcus Reid, Derek Banks, and Tyler Shaw — confirming the WHERE filter was working correctly against the live cloud database.

**SQL Used:**
```sql
SELECT * FROM Employees
WHERE Dept = 'Security';
```

![SQL WHERE Query Results](sql-where-query-results.png)
*SELECT WHERE query results — 3 Security department employees returned with correct ID, Name, and Salary*

---

### 🟠 Step 5 — Ran Aggregate Query (AVG by Department)

Wrote and executed an aggregate query using AVG and GROUP BY to calculate the average salary per department. All four departments returned correct average salary values — Engineering at 111,000, Finance at 89,500, HR at 70,500, and Security at 95,000.

**SQL Used:**
```sql
SELECT Dept, AVG(Salary) AS AvgSalary
FROM Employees
GROUP BY Dept;
```

![SQL Aggregate Query Results](sql-aggregate-query-results.png)
*AVG salary aggregate query results — all four departments with correct average salary values confirmed*

---

### ✅ Step 6 — Ran JOIN Query Across Two Tables

Created a second Managers table and executed an INNER JOIN to combine employee records with their department manager. All 10 employees returned with the correct manager assigned based on department, confirming the JOIN relationship was correctly established between both tables.

**SQL Used:**
```sql
SELECT e.Name, e.Salary, m.Manager
FROM Employees e
JOIN Managers m ON e.Dept = m.Dept;
```

![SQL JOIN Query Results](sql-join-query-results.png)
*INNER JOIN query results — all 10 employees returned with correct manager assignment per department*

---

## SQL Scripts

All SQL scripts used in this project are saved in the `/scripts` folder of this repository.

| Script | Description |
|--------|-------------|
| `create-employees-table.sql` | CREATE TABLE and INSERT statements for Employees |
| `create-managers-table.sql` | CREATE TABLE and INSERT statements for Managers |
| `query-where-filter.sql` | SELECT with WHERE clause filtering by department |
| `query-aggregate-avg.sql` | AVG salary aggregate grouped by department |
| `query-join.sql` | INNER JOIN across Employees and Managers tables |

---

## Skills Demonstrated

| Skill | How It Was Applied |
|-------|--------------------|
| Cloud Resource Provisioning | Deployed Azure SQL Database and SQL Server via Azure Portal |
| Network Security | Configured IP-based firewall rules to restrict database access |
| SQL DDL | Created tables with correct data types and primary key constraints |
| SQL DML | Inserted 10 rows of test data across four departments |
| SQL Querying | Executed WHERE filter, GROUP BY aggregate, and INNER JOIN queries |
| Azure Data Studio | Connected to cloud database and ran all queries via GUI client |
| Cloud Database Admin | Managed serverless database settings, access controls, and schema |

---

## Lessons Learned

**Firewall rules are the first line of defense for a cloud database.** By default, Azure SQL databases block all public connections. Adding a specific client IP to the firewall allowlist means only that exact IP can connect — not a subnet, not a range, not the open internet. In production environments these rules are locked down to application server IPs only, with no direct public access permitted. Understanding how to configure and audit these rules is a foundational cloud security skill.

**Serverless tier means the database pauses when idle.** The serverless compute tier auto-pauses after one hour of inactivity and resumes automatically on the next connection. This is cost-efficient for lab and dev environments but requires understanding the cold start delay. In production, always-on compute tiers are used for latency-sensitive applications. Knowing the difference matters for cloud architecture decisions.

**SQL queries are how you ask questions of data.** A WHERE clause filters rows. An aggregate with GROUP BY summarizes across categories. A JOIN combines data from two related tables. These three patterns cover the majority of real-world database interactions — from pulling a report to investigating an access log. Every cloud engineer, security analyst, and DevOps professional who touches a database uses these patterns daily.

---

## 💼 Real-World Application

Cloud databases power virtually every modern application. Understanding how to provision, configure firewall rules, and query a cloud SQL database is foundational for cloud engineers, cloud security analysts, and DevOps professionals. Security analysts query databases to investigate incidents. Cloud engineers manage access controls and schema. DevOps teams provision and maintain database infrastructure as part of CI/CD pipelines. This project bridges traditional IT database skills to cloud-native infrastructure — a growing requirement across nearly every technical role.

---

## References

- [DataCamp Azure SQL Tutorial](https://www.datacamp.com/tutorial/azure-sql-database)
- [Azure SQL Database Documentation](https://learn.microsoft.com/en-us/azure/azure-sql/database/)
- [Azure Data Studio Download](https://learn.microsoft.com/en-us/azure-data-studio/download-azure-data-studio)
- [Azure SQL Firewall Rules](https://learn.microsoft.com/en-us/azure/azure-sql/database/firewall-configure)
