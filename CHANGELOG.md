# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [6.1.3] - 2026-12-23

### Changed

- Base image updated to `bfren/alpine-s6` [7.1.3](https://github.com/bfren/docker-alpine-s6/blob/v7.1.3/CHANGELOG.md),
  which includes `tzdata`, so setting `BF_TZ` no longer needs network access when the container starts.
  The PostgreSQL and Alpine versions are unchanged.
- `docker-compose.yml` and the Quickstart use `postgresql18-6.1`, as the `postgresql18-6.0` tag no longer gets updates.

## [6.1.2] - 2026-12-21

### Changed

- Base image updated to `bfren/alpine-s6` [7.1.2](https://github.com/bfren/docker-alpine-s6/blob/v7.1.2/CHANGELOG.md),
  which moves to Nushell 0.118.0. Your own Nushell scripts may need changes - see that changelog. The PostgreSQL and
  Alpine versions are unchanged.

## [6.1.1] - 2026-12-16

### Changed

- PostgreSQL 17, 18 and 19 move to Alpine 3.25.1 with the new base image. The PostgreSQL versions are unchanged.

### Security

- Base image updated to `bfren/alpine-s6` [7.1.1](https://github.com/bfren/docker-alpine-s6/blob/v7.1.1/CHANGELOG.md),
  which fixes a use-after-free in BusyBox `awk` (CVE-2026-38753).

## [6.1.0] - 2026-12-06

### Added

- PostgreSQL 19 (19.0), on Alpine 3.25, tagged `postgresql19`, `postgresql19.0` and so on.

### Changed

- Base image updated to `bfren/alpine-s6` [7.1.0](https://github.com/bfren/docker-alpine-s6/blob/v7.1.0/CHANGELOG.md),
  which moves to `bfren/alpine` 4.1.0 and BusyBox 1.38.0.
- PostgreSQL 17 and 18 move from Alpine 3.24 to 3.25 (builds `17.12-r1` and `18.7-r1`). PostgreSQL 14, 15 and 16 stay
  on the same Alpine versions.

## [6.0.4] - 2026-12-03

### Changed

- Base image updated to `bfren/alpine-s6` [7.0.4](https://github.com/bfren/docker-alpine-s6/blob/v7.0.4/CHANGELOG.md),
  which adds `bf pkg install --fallback-revision` and `bf pkg installed`.

## [6.0.3] - 2026-11-25

### Changed

- Base image updated to `bfren/alpine-s6` 7.0.3, which rebuilds BusyBox, figlet and Nushell without changing
  their versions - see the [Alpine + S6 changelog](https://github.com/bfren/docker-alpine-s6/blob/main/CHANGELOG.md).
- PostgreSQL updated to 15.20, 16.16, 17.12 and 18.7.

### Fixed

- README: said your changes to `postgresql.conf` and `pg_hba.conf` are always kept - a restore writes them again, so
  copy them first.
- README: changing the password and moving a database between containers are now lists of steps, and the helper commands
  table shows how to run each command.
- `docker-compose.yml` now matches the README Quickstart - it used PostgreSQL 16 and no password.

## [6.0.2] - 2026-11-10

### Changed

- Base image updated to `bfren/alpine-s6` 7.0.2, which updates Nushell to 0.117.0 (your own Nushell scripts may
  need changes), keeps the container starting when `BF_TZ` cannot be set, and no longer hides `CURRENT_FILE` and
  `FILE_PWD` from services - see the
  [Alpine + S6 changelog](https://github.com/bfren/docker-alpine-s6/blob/main/CHANGELOG.md).
- `BF_PG_DATABASE` accepts spaces as well as commas between database names, as `bfren/mariadb` does.
- The README now says to back up before running `pg-restore`: a restore deletes the current data before loading the
  dump, and `psql` carries on past errors, so a bad dump leaves a partly restored cluster. Restores work as in 6.0.1.

## [6.0.1] - 2026-11-06

### Changed

- Base image updated to `bfren/alpine-s6` 7.0.1, which moves to Alpine 3.22.8 and 3.24.4 (with security fixes) and
  rebuilds BusyBox, figlet and Nushell - see the
  [Alpine + S6 changelog](https://github.com/bfren/docker-alpine-s6/blob/main/CHANGELOG.md).

## [6.0.0] - 2026-11-05

### Changed

- **Breaking:** base image updated to `bfren/alpine-s6` 7.0.0 - see the
  [Alpine + S6 changelog](https://github.com/bfren/docker-alpine-s6/blob/main/CHANGELOG.md).
  `bf env set` must now run as root.
- Images are built and published by the shared `bfren/docker` build workflow (`build.yml`), replacing the separate
  `dev.yml` and `publish.yml` workflows.

### Fixed

- A restore no longer deletes the dump file: it is renamed `dump.sql.restored`, and errors from `psql` (which carries
  on after a failed statement) are saved to `dump.sql.log`, with a warning if any statement failed.
- Backups are written straight to the file instead of being held in memory first, so large databases no longer need
  that much memory to back up.
- `pg-export dump` is refused - `/backup/dump.sql` would replace the whole cluster on the next start.

[6.1.3]: https://github.com/bfren/docker-postgresql/compare/v6.1.2...v6.1.3
[6.1.2]: https://github.com/bfren/docker-postgresql/compare/v6.1.1...v6.1.2
[6.1.1]: https://github.com/bfren/docker-postgresql/compare/v6.1.0...v6.1.1
[6.1.0]: https://github.com/bfren/docker-postgresql/compare/v6.0.4...v6.1.0
[6.0.4]: https://github.com/bfren/docker-postgresql/compare/v6.0.3...v6.0.4
[6.0.3]: https://github.com/bfren/docker-postgresql/compare/v6.0.2...v6.0.3
[6.0.2]: https://github.com/bfren/docker-postgresql/compare/v6.0.1...v6.0.2
[6.0.1]: https://github.com/bfren/docker-postgresql/compare/v6.0.0...v6.0.1
[6.0.0]: https://github.com/bfren/docker-postgresql/compare/v5.0.0...v6.0.0
