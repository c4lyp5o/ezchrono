# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- Removed the unused `@elysiajs/static` package.

## [1.0.3] - 2027-01-01

### Changed
- Dependencies updated.

## [1.0.2] - 2026-12-08

### Changed
- `compose.example.yml` is proxy-neutral: the published `:latest` image on a published port, data in `./<app>-data`, no proxy labels. The README's **Run behind a reverse proxy** section covers the rest.

## [1.0.1] - 2026-12-06

### Changed
- Dependencies updated to their latest releases, with Biome 2.6.10 as the linter.

## [1.0.0] - 2026-11-22

### Changed
- Logs go to the console (`docker logs`) and to rotating files in `$DATA_DIR/logs` (`ezchrono.log`): 5 MB per file, 3 files kept. Each process writes its own file. Console lines are now deadslog's text format instead of JSON.
- All state lives under `DATA_DIR` (`/data` in the image, declared as a volume); the database is `ezchrono.sqlite`. A `data/ezchrono.db` from 0.x keeps being used, with a warning, until it is renamed.
- The Docker image follows the ez standard: Alpine, runs as the unprivileged `bun` user (uid 1000), and a `HEALTHCHECK` that reports healthy within seconds of start.
- CI is two workflows, `test.yml` and `publish.yml`. Merging to `master` publishes `:<version>`, `:latest` and `:sha-<commit>` after the tests (and an image boot check) pass; a `vX.Y.Z` tag is optional and adds a GitHub Release.
- Every push to `development` publishes `:development` and `:sha-<commit>` after the tests, so unreleased changes can be tried without touching `master`.
- Images no longer need a version tag to publish: merging to `master` publishes them.
- Header, sidebar and sign-in use the shared ez `Brand`: the ez icon and the lowercase name.
- Dependencies updated (majors kept only where the tests passed), Docker image on oven/bun 1.4.5, Biome as the linter, and the shared ez favicon.

## [0.3.0] - 2026-11-01

### Changed
- The frontend now uses the shared ez house style (ezllm/ezdyndns): Public Sans, the dark ground and panels, pale status pills, a 1px selection line under the active tab, and Motion transitions between screens.
- The sign-in screen has the three.js backdrop used across the ez apps.
- A light/dark theme switch in the top bar, stored under `ez.theme` (dark by default).

### Added
- A footer with the running version and a link to the source repository.

## [0.2.0] - 2026-11-01

### Added
- Change password for signed-in users; admins can set a new password for any user from the admin console.
- Run history retention (`EZCHRONO_RUN_RETENTION_DAYS`, default 30 days; `0` keeps every run).

### Fixed
- The daily run quota now counts in-flight runs, so a burst of due jobs or concurrent "Run now" clicks can no longer exceed it.
- `?limit=` on run history and the admin job list: non-numeric values return the default instead of a 500, and negative values no longer bypass the row cap.
- A URL path with malformed percent-encoding returns 400 instead of 500.
- Two simultaneous signups for the same email return 409 instead of 500.
- The admin overview no longer counts quota skips as failed runs, and "runs, 24h" now means the same on every admin view.
- The default database path is anchored to the repository root instead of the caller's working directory.
- Failed sign-in counters are pruned instead of growing forever.

## [0.1.0] - 2026-11-01

### Added
- Multi-tenant job scheduling: users add, pause, run, edit and delete cron jobs that call a public HTTP(S) URL.
- Per-user quotas: maximum jobs, maximum runs per rolling 24 hours, and minimum interval between runs. Quota-skipped runs are recorded.
- Admin console: overview counts, all users with live quota usage, edit quotas, role, disable and delete, and a view of recent jobs across tenants.
- Run history per job with status, HTTP code, duration and error.
- Target guard: only http and https, no embedded credentials, no private, loopback, link-local or metadata addresses, no redirects, checked at creation and at every run.
- Session cookies (HMAC-signed, HttpOnly, SameSite=Strict), Argon2id password hashing, per-email lockout after 10 failures in 15 minutes.
- Sign-in backdrop in three.js, paused when the tab is hidden and static under reduced motion.
- Dockerfile, reusable test workflow, and a tag-driven release workflow.
