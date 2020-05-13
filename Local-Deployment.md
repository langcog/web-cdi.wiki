# Instructions for getting web-cdi to work locally

Create a directory to store the local deployment, for example `webcdi-local`
Move into that directory.
Create a virtual environment, eg `virtualenv env -p python3.6`.  This will create the virtual environment in `env`.
Use the virtual environment `source env/bin/activate`
Clone the repo using `git clone https://github.com/langcog/web-cdi.git`.  This will create a sub-directory called `web-cdi`.
Move into `web-cdi` using `cd web-cdi`.

Now you need to create a file with specific certain settings specific to your installation.  The file is `secret_settings.py` and goes into the directory `webcdi`.

`secret_settings.py` contains the following minimum information:

```
import os
import socket

# SECURITY WARNING: don't run with debug turned on in production!
DEBUG = bool(os.environ.get('DEBUG', False))
TEMPLATE_DEBUG = False

ALLOWED_HO`STS = [
    '127.0.0.1',
]

ADMINS = (
    ('Admin Name', 'admin_email@gmail.com'),
)


#Database Settings
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': os.environ['RDS_DB_NAME'],
        'USER': os.environ['RDS_USERNAME'],
        'PASSWORD': os.environ['RDS_PASSWORD'],
        'HOST': os.environ['RDS_HOSTNAME'],
        'PORT': os.environ['RDS_PORT'],
    }
}
#captcha settings
RECAPTCHA_PUBLIC_KEY = 'some recaptcha public key'
RECAPTCHA_PRIVATE_KEY = 'some recaptcha private key'

#Home page links
CONTACT_EMAIL = 'webcdi-contact@stanford.edu'
MORE_INFO_ADDRESS = 'http://mb-cdi.stanford.edu/'
```

You will need to create your database and user in Postgres and save the credential within `secret_settings.py`  in `DATABASES`.

Now, from the virtual environment, run `pip install -r requirements.txt`.  This will install all the required programs and apps.
Next we create the database tables with `./webcdi/manage.py migrate`.
And then we populate it with various forms and data with the following commands
`./webcdi/manage.py populate_instrument`
`./webcdi/manage.py populate_scoring`
`./webcdi/manage.py populate_benchmark`
`./webcdi/manage.py populate_choices`
`./webcdi/manage.py populate_items`

You will need an initial user so create a superuser
`./webcdi/manage.py createsuperuser`

Finally, run `.\webcdi\manage.py collectstatic` (note: this is required even in DEBUG mode for ckeditor and some of the data files used in the templates)

You can now run locally with `./manage.py runserver`

## Using Existing WebCDI database

If you have access to an existing WebCDI database and want to take a copy of it and use you can simply dump the existing database and load it to your Postgres database then provide the credentials to DATABASES in `secret_settings.py`.

Your commands will be something like

`pg_dump -h [dev db hostname from databases.py] -p 5432 -U [db user] [db name] > file.sql `

`psql -h localhost -d [db name] -U [db user] -f file.sql`

