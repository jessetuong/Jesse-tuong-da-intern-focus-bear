# How does SQL help in data analysis?

SQL retrieves exactly the data you need straight from the database. It filters, sorts, joins and summarises large tables quickly, because the work runs on the database server rather than on your laptop.

# What is the difference between filtering (WHERE) and aggregation (GROUP BY)?

WHERE chooses which individual rows to include, before any grouping. GROUP BY combines rows into groups and summarises them with functions like COUNT, SUM or AVG. To filter the grouped results, use HAVING instead of WHERE.

sql
SELECT user_id, COUNT(*) AS sessions
FROM focus_sessions
WHERE created_at >= '2026-12-01'
GROUP BY user_id                   
HAVING COUNT(*) > 5;

# How would you retrieve and analyze user activity data in Focus Bear's database?

Query the activity tables with SELECT, filter by date range or user group with WHERE, and use GROUP BY to calculate metrics such as sessions per user, average focus time per day, or feature usage. JOIN links activity to user details (e.g. plan type). The results can then be loaded into pandas for deeper analysis and charts.

# Why is learning SQL important even if you primarily use Python for analytics?

The data lives in PostgreSQL, so SQL is how you get it out. Filtering and aggregating in SQL first is faster and more efficient than loading whole tables into pandas. SQL is also a core skill expected in almost every data analyst role.
