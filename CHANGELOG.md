# Changelog

## 0.2.0 - 2026-12-23

- Template `pathly-replay` (input `site`): after a deployment, calls `POST /v1/sites/{site}/deployed` with source `ci`. Pathly replays the active scenarios of the site and classifies each one (identical, intended change, regression).

## 0.1.0 — 2026-09-23

- First release of GitLab CI/CD components `pathly-ping` and `pathly-scenario`.
- Self-contained template jobs (stdlib Python + urllib) against `https://api.pathlyhq.com`.
- `scripts/pathly_api.py` + `pathly_cli.py` with pytest coverage fail-under 100%.
- Docs EN/FR with Pathly SEO links to pathlyhq.com and developers pages.
