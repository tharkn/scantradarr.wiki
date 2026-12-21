## What you need

- Your manga as CBZ files, one folder per series.
- A Claude plan. The app translates with [Claude Code](https://claude.com/claude-code): run `claude setup-token` once
  and give the app the token as `CLAUDE_CODE_OAUTH_TOKEN`.
- An OpenID Connect provider for [sign-in](Sign-in), unless only you can reach the app.
- Optional: an NVIDIA card (driver 525 or newer). Without one the processor does the work, much more slowly.

## Container

Images are on `ghcr.io/tharkn/scantradarr` (amd64). Take the version of the
[latest release](https://github.com/tharkn/scantradarr/releases/latest), not `latest`: a version never changes, and
going back is choosing the one before. The bottom of the sidebar shows
the version that is running (on a computer, not on a phone).

    docker run -d --name scantradarr --gpus all -p 8000:8000 \
      --user 1000:1000 \
      -v /srv/media:/media -v /srv/scantradarr:/data \
      -e SCANTRADARR_LIBRARY=/media/Mangas -e SCANTRADARR_OUT=/media/mangas_translated \
      -e CLAUDE_CODE_OAUTH_TOKEN=... \
      -e OIDC_ISSUER=https://sso.example.com -e OIDC_CLIENT_ID=scantradarr -e OIDC_CLIENT_SECRET=... \
      -e PUBLIC_URL=https://scantradarr.example.com \
      -e TZ=Europe/Paris \
      ghcr.io/tharkn/scantradarr:vX.Y.Z

- Leave out `--gpus all` without an NVIDIA card. With one, the host needs the NVIDIA Container Toolkit.
- `--user` must be able to read the library, and write to the translated folder and to `/data`.
- The library and the translated folder must be on the same disk and reached through **one** mounted folder: files
  already in the right language are hardlinked, and that fails between two separate mounts.
- The models (about 320 MB) are downloaded into `/data` the first time they are needed.
- `/healthz` is open, for health checks.

## On a Mac

Needs Python 3.13 and Claude Code, signed in.

    python3.13 -m venv .venv
    .venv/bin/pip install -r requirements-dev.txt
    SCANTRADARR_NO_LOGIN=1 SCANTRADARR_LIBRARY=<english> SCANTRADARR_OUT=<translated> SCANTRADARR_DATA=<data> \
      .venv/bin/uvicorn web:app --host 127.0.0.1 --port 8765

`SCANTRADARR_NO_LOGIN=1` turns the sign-on off: never use it on an address others can reach.
