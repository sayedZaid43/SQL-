# SQL Server Projects

T-SQL work in SQL Server: a pharmacy management project and practice labs from the ITI BI Developer programme.

## Pharmacy management database

[`pharmacy-database/pharmacy-management.sql`](pharmacy-database/pharmacy-management.sql)

Queries and database objects for a pharmacy network with patients, doctors, prescriptions, drugs, manufacturers, employees and sales.

| Area | Examples |
|---|---|
| Queries | Joins, grouping and subqueries, such as the pharmacy with the most employees or drugs priced above average |
| Window functions | Ranking doctors by patients, and drugs by sales |
| Functions | Prescription count and total cost per patient, total prescription value per doctor |
| Stored procedures | Add, update and delete patients, update drugs, add prescriptions |
| Triggers | Update drug stock after a prescription, log drug changes to an audit table, block deletion of employees at pharmacies with sales above 1,000 |
| Rules | Limits on quantity, price and prescription date |
| Performance and reuse | Index on patient name, view joining patients and prescriptions |

## Labs

The `labs` folder has practice exercises on queries, views, functions, stored procedures, triggers, cursors and indexes.
