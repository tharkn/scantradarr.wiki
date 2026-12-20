With `SCANTRADARR_METRICS_PORT=9100`, for example, the app answers Prometheus at `/metrics` on that port. It is off by default
and has no login: let only your monitoring reach it. The app's own port never shows metrics. All names start with `scantradarr_`:

| Metric | Meaning |
| --- | --- |
| `library_files`, `library_translated_files` | files in the library, and those with a translation, per language (counted every 5 minutes) |
| `queue_files`, `queue_paused`, `running_seconds` | files waiting, running and failed; paused by the Claude plan limit or by an error; age of the current file |
| `files_total`, `pages_total` | files finished (`translated`, `linked`, `failed`) and pages translated |
| `stage_seconds_total` | time spent in each stage: `download`, `read`, `translate`, `letter` |
| `claude_requests_total`, `claude_tokens_total` | requests to Claude by result, and tokens by kind |
| `model_loads_total` | models loaded on the `graphics_card` or the `cpu` |
| `database_up`, `process_start_time_seconds` | whether the database answers, and when the app started |

Names of series and files are never in the metrics.
