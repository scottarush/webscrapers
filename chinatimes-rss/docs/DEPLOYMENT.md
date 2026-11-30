# chinatimes-rss — live deployment (aiserver)

Updated: 2026-11-30. This file documents **what actually runs**. The repo
`README.md` "Setup" section and `deploy/systemd/` units describe the original
brief's root-owned design (`/opt/ctime-rss`, `ctime-rss` user,
`/var/lib/ctime-rss`) which was **never used** — see "History" below.

## Pipeline

```
chinatimes.com /cn/ listings ──(polite scrape, ≤1 rps)──▶ ctime-rss (user timer, 10 min)
  └─▶ /home/scott/public/feeds/chinatimes/*.xml + *.atom.xml     (output_dir)
        └─▶ ctime-rss-sync.timer (system, 10 min): rsync -a --delete
              --chmod=F0644,D0755  ──▶ /srv/feeds/chinatimes/     (read-only for nginx)
                └─▶ nginx :8080  http://100.111.235.2:8080/feeds/chinatimes/<slug>.xml
                      └─▶ consumers: sigaobot news-ingest (bind-mounts /srv/feeds/chinatimes
                          read-only and reads all.xml directly; HTTP not required),
                          planned Feeds mode (per-section feeds over HTTP).
```

## Code sync

The aiserver copy is **not a git repo**; it is a mutagen mirror (session
`webscrapers`) of the workstation's `~/projects/webscrapers/`. Editing the repo
on the workstation propagates within seconds; the next timer run picks up
`src/` and `config/` changes. `.venv` lives on aiserver in the repo dir
(editable install of `src/`; `pip install -e .` again there only if a
dependency is added to `pyproject.toml`).

## Configuration (live, not in the repo)

`/home/scott/server-config/` is the runtime `--config-dir`:

- `settings.yaml` — `output_dir=/home/scott/public/feeds`,
  `state_dir=~/.local/state/ctime-rss`, `log_dir=~/.local/log/ctime-rss`,
  `summary_chars=1500`, `max_age_days=7`.
- `sources.yaml` — **symlink to the repo's `config/sources.yaml`**, so the repo
  file *is* the live config once mutagen syncs it.

## Systemd units (all unprivileged; `scott` has linger)

| unit | scope | what |
|---|---|---|
| `ctime-rss.service` | user | `WorkingDirectory=~/projects/webscrapers/chinatimes-rss`, runs `.venv/bin/ctime-rss --config-dir ~/server-config once` |
| `ctime-rss.timer` | user | every 10 min (`OnBootSec=2min`, `RandomizedDelaySec=90`) |
| `ctime-rss-sync.service` | system | `rsync -a --delete --chmod=F0644,D0755 ~/public/feeds/chinatimes/ /srv/feeds/chinatimes/` |
| `ctime-rss-sync.timer` | system | every 10 min (`RandomizedDelaySec=60`) |

## nginx

`/etc/nginx/conf.d/ctime-feeds.conf`: `listen 8080 default_server`;
`/feeds/chinatimes/` → `alias /srv/feeds/chinatimes/`
(`application/rss+xml; charset=utf-8`, 5 min cache); `location = /feeds/README`
serves the UA/contact note referenced by the user agent; everything else 404.

## State & logs

`~/.local/state/ctime-rss/`: `state.db` (items, doc cache etags),
`status.json` (last run), `doccache/`, `compliance.json` (robots decisions).
Logs: `~/.local/log/ctime-rss/ctime-rss.log` (rotated) +
`journalctl --user -u ctime-rss`.

## Ops runbook

- **Force a refresh:** `systemctl --user start ctime-rss.service`
- **Publish immediately (skip the 10-min sync wait):** rerun the sync rsync
  (the directory is owned by `scott`, no sudo needed):
  `rsync -a --delete --chmod=F0644,D0755 ~/public/feeds/chinatimes/ /srv/feeds/chinatimes/`
- **Health:** `cd ~/projects/webscrapers/chinatimes-rss &&
  .venv/bin/ctime-rss --config-dir ~/server-config doctor` — then `validate`.
- **Logs:** `journalctl --user -u ctime-rss -n 40 --no-pager`
- **Change sources/selectors:** edit repo `config/sources.yaml`, let mutagen
  sync (check `~/server-config/sources.yaml` via the symlink), force a run,
  `doctor` + `validate`, publish as above.
- **Reset state** (needed when item URLs change, e.g. the 2026-11-30 /cn/
  switch): `rm -rf ~/.local/state/ctime-rss/{state.db,status.json,doccache}`
  then force a run. First-run flood is bounded — `pubDate` comes from the
  source; `first_seen` is tracked in sqlite.

## Consumers — sigaobot (`~/projects/sigaobot`)

`services/news-ingest` (`docker compose run --rm news-ingest`, or the system
`news-ingest.timer` every 2 h) reads `/srv/feeds/chinatimes/all.xml`
(`FEED_URLS` default), embeds title+summary and upserts into the Chroma
collection `china_news` (container `chroma`, not port-published; query via a
one-off `docker compose run --rm --no-deps --entrypoint python news-ingest`
using `common/rag/rag_common.py`). Idempotent per article guid; prunes older
than `RETENTION_DAYS=90`. Purging the whole collection requires deleting it via
`delete_collection` from inside such a container.

## History

- 2026-10-16 built to the brief in `README.md`/`FINAL_REPORT.md`; the deployed
  layout drifted from day one to the user-timer design above.
- 2026-11-30 feeds switched to the site's Simplified `/cn/` listings (see
  README "Why this path"); state reset, 15 requests, `doctor`/`validate` all
  green; `china_news` purged and rebuilt (200 items, Simplified, `/cn/` urls).
