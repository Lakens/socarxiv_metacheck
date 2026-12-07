# socarxiv_metacheck: notes for continuing the work

These are the working notes for the people who maintain this project. The description for readers is in `README.md`.

This repository is a copy of [psyarxiv_metacheck](https://github.com/Lakens/psyarxiv_metacheck), made on 6 December 2026 (Daniel), without its reports and data. Its `NOTES.md` describes the pages, the scripts, the SURF server and the decisions; everything there holds here too, except what is listed below.

## How this copy differs from psyarxiv_metacheck

- Source: SocArXiv is on the OSF, so `scripts/update.py` lists its preprints with the OSF's API: `https://api.osf.io/v2/preprints/?filter[provider]=socarxiv` (`PROVIDER` in `update.py`). This is the code psyarxiv_metacheck used before PsyArXiv got its own website (before its commit 531c097c9, 4 December 2026). The preprint details in `data/papers/<id>.json.gz` are the OSF's (id, version, address, DOI, title, authors, date, file name), without the extra fields PsyArXiv's own website gives.
- New preprints and 100 older ones: `BACKFILL_LIMIT = 100` in `update.py` (Daniel, 6 December 2026; it was 0 at first). The first run notes the time and checks nothing; from then on, every preprint published after it is checked, the newest first. The OSF's list cannot be sorted by `date_published` (it ignores that sort), so the first run does not ask for the newest preprint. This repository started with `data/state.json` written by hand, with `newest` at 6 December 2026, 05:09 UTC, so its first report is on `f5m92_v1` (the test of 6 December 2026). Older preprints are checked one day at a time going back, from the first run's day, when no new preprint is waiting, until 100 have been sent to the server (`backfill_sent` in `data/state.json`; a preprint skipped for its file does not count). At most one older preprint an hour (`OLDER_GAP_MINUTES = 60`, Daniel, 6 December 2026; the time of the last one is `older_sent_at` in `data/state.json`): with five sites sending them about 30 an hour, the SURF server's OSF key reached the OSF's limit (10,000 requests a day per account). New preprints and checks again do not wait.
- No posts on Mastodon or Bluesky: `mastodon_posts.py` is left out, and `watch.py` does not look for posts.
- Left out: the browser extension (`extension/`) and `scripts/extract_files.py` (participants from the data files, run by hand on Daniel's computer). The participants section of the page of totals stays empty.
- pCloud: off until the GitHub secrets `PCLOUD_TOKEN` and `PCLOUD_HOST` are set in this repository (see psyarxiv_metacheck's notes); the files then go to `/metacheck_downloads/socarxiv/`.
- The site: https://lakens.github.io/socarxiv_metacheck/ (GitHub Pages, source "GitHub Actions").

## Sharing the SURF server

This site sends its jobs to the same SURF server as psyarxiv_metacheck, medrxiv_metacheck and the other copies. Each site runs on its own and has at most one job on the server; a site sends a job only while fewer than `SERVER_PLACES` (3) jobs run and none waits, so one of the server's 4 places stays free for other people. The sites take turns without a fixed order. When `SERVER_PLACES`, `REST_SECONDS` or `POLL_SECONDS` change in one site, change them in all.

## Keys

API keys are in `OneDrive\Documents\.Renviron`. Do not put keys in this repository.

The OSF key: each check carries the sites' own OSF key (`key_osf`, from the GitHub secret `OSF_PAT`, an OSF account of its own; Daniel, 7 December 2026), so the checks' OSF requests count against that account and not against the SURF server's key, which stays for the website's visitors. The server's key had reached the OSF's limit (10,000 requests a day per account) on 6 and 7 December.
