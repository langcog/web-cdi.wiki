# Instructions for getting web-cdi to work locally

Locally, the site is run under docker.  Within web-cdi main directory create an `.env` file.  There are a number of settings you want here which are read by `webcdi/settings/local-settings.py`.  Refer to this file and add settings as required.

Run locally by building the environment with `docker-compose -f local-docker-compose.yml build`.
Then run `docker-compose -f local-docker-compose.yml rum --rm web python manage.py collectstatic` (note: this is required even in DEBUG mode for ckeditor and some of the data files used in the templates) 
Finally, run `docker-compose -f local-docker-compose.yml up`


## Using Existing WebCDI database

If you have access to an existing WebCDI database and want to take a copy of it and use you can simply dump the existing database and load it to your Postgres database then provide the credentials to DATABASES in `secret_settings.py`.

Your commands will be something like

`pg_dump -h [dev db hostname from databases.py] -p 5432 -U [db user] [db name] > file.sql `

`psql -h localhost -d [db name] -U [db user] -f file.sql`

