# Why is it more secure to use a .env file for database credentials instead of hardcoding them?

Hardcoded credentials end up in Git history and on GitHub, where anyone with repo access can see them, and they stay in the history even after you delete them. A .env file keeps secrets out of the code and is excluded with .gitignore, so they're never committed. It also lets each person or environment (local, staging, production) use different credentials without changing the code, and makes it easy to rotate a password.

# How can python-dotenv simplify managing environment variables in Jupyter?

One call, load_dotenv(), reads the .env file and loads every value as an environment variable, which you then access with os.getenv(). There's no need to set variables manually in the terminal before starting Jupyter, and the same notebook works on any machine that has its own .env file.
