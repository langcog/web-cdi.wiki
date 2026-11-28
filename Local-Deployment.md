_Updated with Claude Opus 5.5 (Nov 2026)._

# Running Web-CDI locally

Local development runs in Docker. The maintained instructions are in
**[DEVELOPMENT.md](https://github.com/langcog/web-cdi/blob/master/DEVELOPMENT.md)**
in the repository. In short:

```bash
cp .env.example .env            # then set RDS_PASSWORD to any value
docker compose build web
docker compose up -d db web
docker compose exec web ./manage.py migrate
docker compose exec web ./manage.py collectstatic --noinput
make docker-db-populate         # loads instruments, scoring, norms, items
docker compose exec web ./manage.py createsuperuser
```

The site is then at http://localhost:8001 (researcher console `/interface/`,
admin `/wcadmin/`).

## Using a copy of real data

Production data is Stanford Moderate Risk and stays in Google Cloud: don't
copy it to a laptop. For realistic testing use staging (a scrubbed copy
behind Google sign-in) or the synthetic data loaded above.
