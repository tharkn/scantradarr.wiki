The app supports OIDC login, with PKCE. At your provider, set the redirect address to `<PUBLIC_URL>/auth/callback` and allow
the scopes `openid`, `profile` and `groups`.

Without the sign-on settings the app refuses to start. `/healthz` is open, for health checks.
Sessions last 12 hours; deleting `session_key` in the data folder signs everyone out.

`SCANTRADARR_NO_LOGIN=1` turns the sign-on off: never use it on an address others can reach.

| Variable | Meaning |
| --- | --- |
| `OIDC_ISSUER` | address of your OIDC provider, e.g. `https://sso.example.com` |
| `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` | from your OIDC provider |
| `PUBLIC_URL` | address of the app, e.g. `https://scantradarr.example.com` |
| `OIDC_GROUP` | only this group may sign in, e.g. `admins`; leave out for everyone with an account |
