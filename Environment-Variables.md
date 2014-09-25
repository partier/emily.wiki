The main configuration of Heroku apps is setup using the environment variables. This includes usernames, keys, passwords, etc. This allows us to change the configuration easily across many copies and deployments. Here's a list of the current environment variables extended to Emily:

|Variable|Description|
|--------|-----------|
|`HEROKU_API_KEY`|API key necessary to control Gatsby instances|
|`GATSBY_APP_NAME`|Name of the Gatsby app to use with this instance|
|`EMILY_URL`|URL for this Emily instance|
|`DB_HOST`|Database host|
|`DB_PORT`|Database port (should always be 5432, but just in case)|
|`DB_NAME`|Database name|
|`DB_USER`|Database user|
|`DB_PASSWORD`|Database password|

These are accessed through the `os.environ` dictionary in Python