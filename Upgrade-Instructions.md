_Updated with Claude Opus 5.5 (Nov 2026)._

These notes are for groups running **their own copy** of Web-CDI. webcdi.org
itself deploys automatically (see [Deploying Updates](https://github.com/langcog/web-cdi/wiki/Deploy-Changes-to-Development-and-Production-Servers)).

# November 2026
## Main Updates
- The CAT runs in the browser (jsCat); the separate CAT API and
  `CAT_API_URL` are no longer needed.
- Django 5 and updated dependencies; logout is POST-only.
- Percentiles follow the CDI Advisory Board's rules (interpolation of coarse
  tables, "<1" and 99 at the ends); CAT summaries use the stored ability
  estimate. **Rescore after upgrading** (below).
- Minimum completion time defaults by form (3 minutes for Words & Gestures and
  Words & Sentences, 2 for others); before it passes, the last page shows a
  disabled Submit button with a wait message.
- New translations, a Dutch CAT background form without location, and many
  fixes (see the site's [changelog page](https://webcdi.org/changelog/)).

## Upgrade Instructions
1. Pull the latest `master` and install `requirements.txt`, or build
   `deploy/Dockerfile` (gunicorn, static files served by WhiteNoise).
2. Check your environment against `.env.example`: `SECRET_KEY` is required
   when `DEBUG` is off, and `AWS_INSTANCE` should be false unless you use the
   AWS Secrets Manager setup.
3. Run:

```
    python ./manage.py migrate --noinput
    python ./manage.py collectstatic --noinput
    python ./manage.py load_instruments
    python ./manage.py update_summary_data
```

`load_instruments` runs the numbered `01`–`06` population commands in one
transaction. `update_summary_data` rescores every completed administration
(about 15 minutes for 30,000 forms).

4. Schedule `python ./manage.py crontab_scoring` every 10 minutes (scores
   newly completed forms).

# 1 August 2025
## Main Updates
Inclusion of Dutch CAT instrument and the CAT API.

## Upgrade Instructions

1. Pull the latest merge
2. Run pip install -r requirements.txt
3. Update the .env file to include the url of where the CAT API is installed
4. Run the following 

```
    python ./manage.py migrate --noinput
    python ./manage.py collectstatic --noinput
    python ./manage.py 01_populate_instrument_family
    python ./manage.py 02_populate_instrument
    python ./manage.py 03_populate_scoring
    python ./manage.py 04a_delete_benchmark
    python ./manage.py 04_populate_benchmark
    python ./manage.py 05_populate_choices
    python ./manage.py 06_populate_items
```


# 31 July 2023
## Main Updates

Issue 147: Dependency Questions:  The primary development here was to provide the functionality that depending on the response on page X, questions on page Y (Y must be greater than X) will be shown or not.

## Upgrade process

install the code then run 


```
    python ./manage.py migrate --noinput
    python ./manage.py collectstatic --noinput
    python ./manage.py 01_populate_instrument_family
    python ./manage.py 02_populate_instrument
    python ./manage.py 03_populate_scoring
    python ./manage.py 04a_delete_benchmark
    python ./manage.py 04_populate_benchmark
    python ./manage.py 05_populate_choices
    python ./manage.py 06_populate_items
```

# 31 May 2023

The deployment of the latest version requires:

1. pulling the latest merge
2. run pip install -r requirements.txt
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

4 add the following job to run hourly via crontab python ./manage.py crontab_scoring
