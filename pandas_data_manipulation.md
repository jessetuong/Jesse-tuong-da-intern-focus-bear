# What are the advantages of using Pandas for data manipulation?

Pandas loads data from CSV, JSON, Excel and SQL into a DataFrame with one line of code. Filtering, grouping, merging and cleaning are fast and need little code, and it handles far more rows than Excel. Every step is written in code, so the analysis is repeatable and easy to share or automate.

# How do you filter and aggregate data in Pandas?

Filter with conditions: df[df["minutes"] > 25], or df.query("minutes > 25").
Sort with df.sort_values("minutes", ascending=False).
Aggregate with groupby: df.groupby("user")["minutes"].mean(), or .agg(["sum", "mean", "count"]) for several stats at once.
Pivot to reshape into a summary table: df.pivot_table(index="user", columns="day", values="minutes", aggfunc="sum").
Merge to join datasets on a shared column: pd.merge(sessions, users, on="user_id").
What techniques help handle missing or incorrect data?
Find problems with df.isna().sum(), df.duplicated() and df.describe().
dropna() removes rows with missing values.
fillna() fills gaps with a default value, or the mean/median.
replace() fixes incorrect or inconsistent values (e.g. "Yes"/"yes" → True).
drop_duplicates() removes repeated rows, and astype() / pd.to_datetime() fix wrong data types.

# How would Pandas be useful for analyzing Focus Bear's user activity data?

Pandas could clean raw session and habit logs, then group them by user, day or feature to measure focus time, routine completion and retention. Merging activity data with user info shows how different user groups behave, and pivot tables make weekly trends easy to report.
