The queue, the glossaries and the translations are in a database. There is nothing to set up: by default it is a SQLite
file, `scantradarr.db` in the data folder.

To use PostgreSQL (tested with 16), create an empty database and its user, then fill in the **Database** page of Settings. The
app tests the connection before it switches. Or add this to `config.yaml` and restart the app:

```yaml
postgres:
  host: postgres.example.com
  port: 5432                # these three can be left out when they are as here
  database: scantradarr
  user: scantradarr
  password: "secret"
```

When the environment variable `SCANTRADARR_POSTGRES_PASSWORD` is set, it is used instead of that password, which can then
not be changed in the app.

The app makes its tables. The first time, it copies what the SQLite file holds, then no longer uses that file. Going back
to SQLite does not copy anything back. If PostgreSQL can't be reached when the app starts, it stops and says why: it never
falls back to SQLite, which would show old data.

To back up the app, copy the data folder while the app is stopped, plus the PostgreSQL database if you use one.
