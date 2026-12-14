# What makes PostgreSQL a good choice for data analytics?

It is free, reliable and handles large datasets well. It has strong analytics features: window functions, CTEs (WITH queries), JSON/JSONB support for flexible data such as app event logs, and indexes for fast queries. It also connects easily to Python (pandas, SQLAlchemy) and BI tools.

# How do JOIN operations help in analyzing relational data?

Data is split across related tables (e.g. users, sessions, habits). A JOIN combines them on a shared key such as user_id, so you can analyse activity alongside user details, for example average focus time by subscription plan.

sql
SELECT u.plan, AVG(s.duration_minutes) AS avg_focus
FROM users u
JOIN focus_sessions s ON u.id = s.user_id
GROUP BY u.plan;

# What are window functions, and how can they be used for user trend analysis?

Window functions calculate across related rows without collapsing them into one row the way GROUP BY does. They are useful for running totals, rankings, moving averages and comparing each user's activity to their previous session or day, which helps track engagement trends and streaks.

sql
SELECT user_id, session_date, duration_minutes,
       AVG(duration_minutes) OVER (
         PARTITION BY user_id ORDER BY session_date
         ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
       ) AS avg_7_sessions
FROM focus_sessions;

# Why is query optimization important, and how does EXPLAIN ANALYZE help?

Slow queries on large tables waste time and can slow down the production database. EXPLAIN ANALYZE runs the query and shows the actual execution plan and timing: whether it used an index or scanned the whole table, and which step was slowest. This shows where to add indexes or rewrite the query.
