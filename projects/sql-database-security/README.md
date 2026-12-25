# Project 03: SQL and Database Security

## Project Overview

This project introduces SQL fundamentals and demonstrates how database queries can help security professionals investigate and analyze information.

SQL (Structured Query Language) is an important skill in cybersecurity, particularly for database management, security investigations, and data analysis.

## 1. SQL Fundamentals

Common SQL commands include:

| Command | Description |
|---|---|
| SELECT | Retrieves data |
| FROM | Specifies the table |
| WHERE | Filters records |
| ORDER BY | Sorts results |
| GROUP BY | Groups records |
| COUNT | Counts records |

## 2. Example Database Scenario

Imagine a company maintains a database containing employee information.

The following SQL query retrieves all records from an employee table:

```sql
SELECT * FROM employees;
```

## 3. Security Investigation Example

A security analyst may investigate failed login attempts using SQL.

Example:

```sql
SELECT username, COUNT(*) AS failed_attempts
FROM login_attempts
WHERE status = 'failed'
GROUP BY username
ORDER BY failed_attempts DESC;
```

This query identifies usernames associated with the highest number of failed login attempts.

## 4. Database Security Best Practices

- Use strong authentication.
- Apply role-based access control.
- Follow the principle of least privilege.
- Protect sensitive database information.
- Use parameterized queries to prevent SQL injection.
- Monitor suspicious database activity.

## 5. Skills Demonstrated

- SQL Fundamentals
- Database Queries
- Data Filtering
- Security Log Analysis Concepts
- Database Security Awareness

## Conclusion

SQL is a valuable tool for cybersecurity professionals because it helps analyze data, investigate suspicious activity, and support security operations.

**Author:** Francisco Maumbu  
**Project:** Cybersecurity Portfolio  
**Status:** Foundational Learning Project
