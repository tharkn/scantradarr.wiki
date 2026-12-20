## Files

| | |
| --- | --- |
| `translate.py` | does the work; also usable alone, see `python translate.py --help` |
| `web.py`, `static/` | the web app around it (FastAPI, plain HTML, CSS and JavaScript) |
| `languages.py` | the languages |
| `db.py` | the database: SQLite or PostgreSQL |
| `config.py` | reads and writes `config.yaml` |
| `metrics.py` | metrics for Prometheus |
| `model_files.py` | the models: names, checksums, download |
| `AGENTS.md` | rules for AI agents that edit this project |

## Tests

.venv/bin/python -m pytest tests -q

On SQLite by default. On PostgreSQL, with a database kept for this (its tables are deleted):

    TEST_POSTGRES="host port database user password" .venv/bin/python -m pytest tests -q

## Releases

On every push to `main`, GitHub Actions runs the tests, then builds the image with two tags: `latest`, and
`sha-<commit>`. Publishing a GitHub release, named like `v1.2.3`, gives the image of its commit that version as a third
tag.

Rules for AI agents that edit the project are in [`AGENTS.md`](https://github.com/tharkn/scantradarr/blob/main/AGENTS.md).
