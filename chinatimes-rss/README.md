# chinatimes-rss (ctime-rss)

Self-hosted RSS 2.0 + Atom publisher for 中国时报 (chinatimes.com), written by
the `chinatimes-rss` brief. Runs on **aiserver** as a systemd timer, publishes
static XML at `http://100.111.235.2:8080/feeds/chinatimes/` (see
`docs/DEPLOYMENT.md` for the real topology). Published feeds are
**Simplified Chinese** (`language: zh-Hans`).

## Why this path

China Times publishes **no working feeds** (verified 2026-10-16):

- All 6 official RSS candidates → `404` (chinatimes.com) or `522` (wantchinatimes.com).
- Homepage announces no `<link rel="alternate" type="application/rss+xml">`.
- Section listings are **server-rendered static HTML** (no JS hydration), paginate
  with `?page=N`, and `robots.txt` (`User-agent: *`, only `Disallow: /cdn-cgi/rum`
  and `/ads/`) allows every path used.

So `sources.yaml` declares `kind: html` feeds with YAML selectors. The RSS and
JSON parsers exist and are tested — if the site ever publishes feeds again,
adding a section or switching a source to `kind: rss` is a YAML edit only.

### Simplified Chinese via /cn/ (probed 2026-11-30)

Feeds previously carried Traditional text; they now read the site's own
Simplified section, `https://www.chinatimes.com/cn/…`, directly (**no local
conversion, no extra requests**). Probe of all 8 sections: every `/cn/<same
path>` listing returned `200` with the same markup (`div.articlebox-compact`
et al. find 20 items/page), the text is Simplified **in the server HTML**
(pages carry `hreflang="zh-Hans"` alternates; no JS conversion involved), and
item links point at `/cn/…` article URLs. `robots.txt` (checked 2026-11-30)
has no `/cn` rule for our UA — only the same two `Disallow` lines under
`User-agent: *`. Feed titles, the byline (中时新闻网) and generated strings
(truncation suffix, attribution) are Simplified too; the `language` key in
`sources.yaml` drives `<language>` (RSS) / `xml:lang` (Atom) / item `lang`.

## Feed URLs (once deployed)

| slug | RSS | Atom |
|---|---|---|
| realtime 即时 | `/feeds/chinatimes/realtime.xml` | `realtime.atom.xml` |
| focal 重点闻 | `focal.xml` | `focal.atom.xml` |
| china 两岸 | `china.xml` | `china.atom.xml` |
| world 国际 | `world.xml` | `world.atom.xml` |
| money 财经 | `money.xml` | `money.atom.xml` |
| sports 体育 | `sports.xml` | `sports.atom.xml` |
| showbiz 娱乐 | `showbiz.xml` | `showbiz.atom.xml` |
| opinion 言论 | `opinion.xml` | `opinion.atom.xml` |
| all 全部 | `all.xml` | `all.atom.xml` |

Same slugs and file names as the Traditional feeds they replace; item links
now point at `https://www.chinatimes.com/cn/…` article pages.

## Setup (aiserver)

**The live deployment is documented in [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md)**
— user-systemd timer running from `~/projects/webscrapers/chinatimes-rss`
(mutagen-mirrored from this workstation), runtime config in `~/server-config`
(`sources.yaml` symlinks to the repo's), output staged to `~/public/feeds` and
rsynced to `/srv/feeds/chinatimes` by a second timer, served by nginx on
`:8080`. The sections below describe the original brief's design
(`/opt/ctime-rss`, dedicated `ctime-rss` user, `/var/lib/ctime-rss`,
`deploy/systemd/` + `deploy/nginx/` units) which was **never deployed**; the
repo files are kept for a hypothetical fresh root-owned install.

```bash
sudo useradd -r -s /usr/sbin/nologin ctime-rss
sudo mkdir -p /opt/ctime-rss /srv/feeds/chinatimes /var/lib/ctime-rss /var/log/ctime-rss
sudo rsync -a --exclude .venv --exclude 'out-*' --exclude 'state-*' --exclude 'logs-*' \
     ./ /opt/ctime-rss/
cd /opt/ctime-rss
sudo python3 -m venv .venv && sudo .venv/bin/pip install -e .
sudo chown -R ctime-rss:ctime-rss /opt/ctime-rss /var/lib/ctime-rss /var/log/ctime-rss
sudo chown root:root /srv/feeds && sudo mkdir -p /srv/feeds/chinatimes
sudo cp deploy/systemd/ctime-rss.{service,timer} /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now ctime-rss.timer
sudo systemctl start ctime-rss.service        # first run now
systemctl list-timers | grep ctime
```

nginx (existing LAN server block): include `deploy/nginx/feeds.conf`.

`/srv/feeds` is written by user `ctime-rss`; nginx only reads it.

## Ops runbook

Live paths (`~/server-config`, user units) — full details in
[`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md). On aiserver as `scott`:

- **Force a run:** `systemctl --user start ctime-rss.service`
- **Publish to /srv/feeds now:** rerun the sync rsync
  (`rsync -a --delete --chmod=F0644,D0755 ~/public/feeds/chinatimes/ /srv/feeds/chinatimes/`)
  or wait for `ctime-rss-sync.timer` (≤10 min).
- **Logs:** `journalctl --user -u ctime-rss -n 40 --no-pager` or
  `~/.local/log/ctime-rss/ctime-rss.log` (rotated 1 MB × 3, never response bodies).
- **Health table:** `cd ~/projects/webscrapers/chinatimes-rss &&
  .venv/bin/ctime-rss --config-dir ~/server-config doctor`
- **Probe sources on demand:** same path, `discover` subcommand.
- **Add a section / fix a selector:** edit `config/sources.yaml` (all selectors
  live there; it is the live config via symlink), run `make check` locally,
  let mutagen sync, force a run, confirm with `doctor`. **Never a code edit.**
- **Reset state:** `rm -rf ~/.local/state/ctime-rss/{state.db,status.json,doccache}`
  then force a run. First-run flood is bounded: `<pubDate>` always comes from
  the source, `first_seen` is tracked separately in sqlite.

## Politeness & compliance (hard limits, enforced in code)

- UA `ChinaTimesRSS/1.0 (+https://aiserver.lan/feeds/README; contact: abuse@aiserver.lan)`
  — single honest UA, no rotation, no spoofing, no proxies, no cookies.
- ≤ 1 req/s/host, host concurrency 1, 2–4 s jitter, ≤ 40 requests/run,
  conditional GET (ETag/Last-Modified), exponential backoff + full jitter on
  429/5xx honoring `Retry-After`, **abort the run after 3 consecutive 429/403**.
- 400 KB hard cap per response (aborts above).
- robots.txt fetched once per 6 h with the real UA; every used path's
  allow/disallow decision is logged; disallowed paths are skipped and recorded
  in `state_dir/compliance.json` (`~/.local/state/ctime-rss`) and surfaced by
  `doctor`.
- Content: title/link/timestamp/images + ≤ 1500 chars of text per item, source
  link and attribution on every item. No paywall/login/DRM touching.

**If the site blocks a path:** the run stops using that path, records it, and
`doctor` shows it. Compliant responses, in order: lengthen the interval → drop
the path/section → ask the operator. **Never evade.** (Public mirrors such as
RSS-bridge instances exist as a last-resort fallback note only; not used.)

## Dev

```bash
python3 -m venv .venv && .venv/bin/pip install -e '.[dev]'
make check     # ruff + ruff format --check + pytest (offline, fixtures only) + validate
```

`pytest` performs **zero network calls**; fixtures/ (≤4 KB, ≤5 items) drive the
HTML, RSS and JSON pipelines.
