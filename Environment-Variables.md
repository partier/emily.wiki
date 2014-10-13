The main configuration of Heroku apps is setup using the environment variables. This includes usernames, keys, passwords, etc. This allows us to change the configuration easily across many copies and deployments. Here's a list of the current environment variables extended to Emily:

|Variable|Description|
|--------|-----------|
|`DATABASE_URL`|Database connection URL. Automagically provided by Heroku|
|`WEB_CONCURRENCY`|Number of sub-routines available to Gunicorn|

These are accessed through the `os.environ` dictionary in Python