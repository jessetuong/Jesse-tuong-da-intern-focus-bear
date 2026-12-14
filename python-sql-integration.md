# Why is it useful to query databases directly from Python instead of using a SQL client?

The whole workflow can live in one script: fetch the data, clean it with pandas, chart it and save a report. It can be automated and scheduled, so it's repeatable, with no manual copying or exporting from a SQL client. It also lets you combine database data with other sources such as CSVs or APIs.

# How does psycopg differ from psycopg2?

psycopg (version 3) is the modern rewrite of psycopg2. It adds native async support and server-side parameter binding, and has better COPY support for fast bulk loading plus a separate connection pool package (psycopg_pool). It uses the same basic connect → cursor → execute pattern. psycopg2 is older and still widely used, but new projects are recommended to use psycopg.

# How can Pandas help with post-query data transformation?

pd.read_sql() loads query results straight into a DataFrame. From there pandas can clean missing values, convert data types and dates, create new columns, group and pivot, merge with other data, and feed charts or exports (CSV/Excel). Some steps are easier in pandas than in SQL, such as reshaping or quick exploration.

# How could this integration be used to generate automated reports for Focus Bear?

A scheduled Python script (e.g. a cron job or GitHub Action) could query PostgreSQL for the latest user activity, calculate metrics such as daily active users, focus time and retention with pandas, create charts, and save or email a weekly report or update a dashboard. No manual work would be needed.
