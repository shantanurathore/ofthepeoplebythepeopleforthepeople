# Congress Laws Tracker

A project to track U.S. House and Senate bills and joint resolutions using official Congress.gov data.

## Technical setup

- **Source** · The [Congress.gov API](https://api.congress.gov/) provides lists of measures, bill details, and legislative actions.
- **Importer** · A local Python command-line tool uses `psycopg` to write to PostgreSQL. It checks the four measure types (`H.R.`, `S.`, `H.J.Res.`, and `S.J.Res.`), fetches details and action histories for new or changed measures, and records the outcome of each refresh.
- **Database** · The local PostgreSQL 16 database `congress_tracker` has a `tracker` schema. One record per Congress, measure type, and bill number links to the measure’s official action history. Each bill and its actions save together in a transaction.
- **Querying** · The schema provides `tracker.bill_list` for bill records, `tracker.action_timeline` for legislative actions, and `tracker.refresh_status` for import results.

## Running the local importer

The importer and migration files are currently in local development. The commands below refer to those files.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python congress_tracker.py migrate
.venv/bin/python congress_tracker.py sync
```

Run the migration against an existing `congress_tracker` database, or use `TRACKER_DATABASE_URL` to select a different database. The refresh command requires `CONGRESS_API_KEY` in the environment. Store credentials outside the repository. A refresh defaults to the current Congress. Pass `--congress` to select another Congress.

The database schema has been applied locally. The first live import is pending a working Congress.gov API key.
