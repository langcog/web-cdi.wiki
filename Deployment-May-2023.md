The deployment of the latest version requires:

1. pulling the latest merge
2. run `pip install -r requirements.txt`
3. run the following:
```
    python ./manage.py migrate --noinput;
    python ./manage.py collectstatic --noinput;
    python ./manage.py 01_populate_instrument_family;
    python ./manage.py 02_populate_instrument;
    python ./manage.py populate_scoring;
    python ./manage.py populate_benchmark;
    python ./manage.py populate_choices;
    python ./manage.py populate_items;
```
4 add the following job to run hourly via crontab
    `python ./manage.py crontab_scoring`
