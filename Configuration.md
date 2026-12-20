## config.yaml

In `config.yaml`, in the data folder. The app creates it at the first start, and Settings edits the same file. Settings has four pages: General (folders, language, models, files at the same time), Schedule,
Glossary (the [glossary of all series](Glossaries)) and Database:

```yaml
library: "/media/Mangas"
translated: "/media/mangas_translated"   # gives /media/mangas_translated_fr/Hell Mode
language: "fr"
languages: ["fr", "es"]               # checked in Settings; only fr is supported for now
models_url: "https://scantradarr.s3.fr-par.scw.cloud"
parallel: 1                           # files translated at the same time, 1 to 4
automatic:
  enabled: true
  from: "01:00"
  until: "07:00"
  files: 10                         # a day, at most
  series: chosen                    # or all
series:                             # only those with their own choices
  Hell Mode:
    language: fr
    automatic: true
```

`languages` lists the languages you want. Only French is supported for now: the others (Spanish, Portuguese, Italian,
German and more) can be checked and are kept for later, but nothing is translated into them. `language` is the default
and must be a checked one.

A change made in the app is written at once and keeps your comments. After editing the file by hand, restart the app.
The app adds the language code and the series to `translated`, and creates the folders that are missing. Files already
translated don't follow when you change it: move them yourself.

## Environment variables

Logins, keys and the places of things are environment variables:

| Variable | Meaning |
| --- | --- |
| `SCANTRADARR_LIBRARY`, `SCANTRADARR_OUT`, `SCANTRADARR_DATA` | English files (read only), translated files, and what the app keeps: `config.yaml`, models, SQLite database. `/media/mangas`, `/media/mangas_translated`, `/data` in the container |
| `SCANTRADARR_POSTGRES_PASSWORD` | used instead of the PostgreSQL password in `config.yaml`, and locks it in Settings |
| `SCANTRADARR_CONFIG` | another place for `config.yaml` |
| `SCANTRADARR_MODELS_URL` | first value of the models address; default: the public bucket of the project |
| `SCANTRADARR_LANGUAGE` | first value of the language in Settings; default `fr`, the only one for now |
| `OIDC_ISSUER` | address of your OIDC provider, e.g. `https://sso.example.com` |
| `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` | from your OIDC provider |
| `PUBLIC_URL` | address of the app, e.g. `https://scantradarr.example.com` |
| `OIDC_GROUP` | only this group may sign in, e.g. `admins`; leave out for everyone with an account |
| `SCANTRADARR_METRICS_PORT` | optional: serves metrics on this port, see Metrics |
| `CLAUDE_CODE_OAUTH_TOKEN` | from `claude setup-token` |
| `CLAUDE_MODEL` | default `sonnet` |

`SCANTRADARR_LIBRARY`, `SCANTRADARR_OUT`, `SCANTRADARR_LANGUAGE` and `SCANTRADARR_MODELS_URL` only count
for what `config.yaml` doesn't say, so in practice for the first start. In the container, only mounted folders can be chosen.

The library and the translated folder must be on one mounted folder: see [Installation](Installation).
