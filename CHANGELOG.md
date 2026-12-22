# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_(no unreleased changes yet)_

## [1.10.4] - 2026-12-22

### Changed

- **`zabbix/zabbix-web-nginx-pgsql:7.0.32-ubuntu` moved to `zabbix/zabbix-web-nginx-pgsql:7.0.33-ubuntu`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`zabbix/zabbix-server-pgsql:7.0.32-ubuntu` moved to `zabbix/zabbix-server-pgsql:7.0.33-ubuntu`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`zabbix/zabbix-agent2:7.0.32-ubuntu` moved to `zabbix/zabbix-agent2:7.0.33-ubuntu`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.10.3] - 2026-12-19

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:3b20550d48c2…` to `sha256:dc4093953f10…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.2] - 2026-12-17

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:91b9edc40277…` to `sha256:3b20550d48c2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **ShellCheck 0.12.0 no longer fails this repository's CI.** The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [1.10.1] - 2026-11-25

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:10f9e886f772…` to `sha256:91b9edc40277…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.10.0] - 2026-11-22

### Added

- **The stack comes up under podman-compose on a host without systemd.** Docker
  runs health checks in its daemon; podman schedules them with systemd timers,
  and a podman built without systemd (Alpine's, and that of the other OpenRC
  systems) creates no timer and runs no check at all. On Alpine with podman 5.8
  and podman-compose 1.6, PostgreSQL stayed `Up (starting)` for good, and
  podman-compose, waiting for `condition: service_healthy`, left every other
  container `Created` and never returned. `podman-healthchecks.sh` runs the
  checks itself, every 10 seconds or once for cron, and `up` carries on at its
  next round, even when it was started while `up` was already waiting. The
  README's new Podman section says when it is needed and how to keep it
  running. The compose file is unchanged, and so is everything on Docker.
- **CI boots the stack under podman-compose 1.6 on Alpine 3.24 without
  systemd, on every run.** The job first proves that no health check runs and
  `up` waits, then starts the script and requires every container healthy and
  the web API answering. It is `tests/podman-up.sh --no-systemd`, which refuses
  to start where the `zabbix` project already has containers or volumes, since
  it ends with `down -v`.
- **The README names a second podman problem, on hosts with AppArmor.** With
  `no-new-privileges`, podman's AppArmor profile denies the signals `gosu` in
  PostgreSQL's entrypoint sends between its own threads, and PostgreSQL never
  starts. Measured on GitHub's Ubuntu 26.04 runner with podman 5.7.0; Docker is
  not affected, and this file cannot avoid it without dropping
  `no-new-privileges` for Docker too.

### Fixed

- **The README's success check no longer names a Zabbix patch version** that the
  next pin refresh makes wrong: it said 7.0.31 while the stack answered 7.0.32.

## [1.9.13] - 2026-11-20

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:5a407822929c…` to `sha256:10f9e886f772…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.12] - 2026-11-14

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:1aac5b49cefd…` to `sha256:5a407822929c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.9.11] - 2026-11-07

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:1149d80408a6…` to `sha256:1aac5b49cefd…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.10] - 2026-11-06

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:40e8c839f86c…` to `sha256:1149d80408a6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.9] - 2026-11-01

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:64b99032e218…` to `sha256:40e8c839f86c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.8] - 2026-10-30

### Security

- **`zabbix/zabbix-server-pgsql:7.0.32-ubuntu` was rebuilt upstream**; the pin moved from `sha256:bdff363914d3…` to `sha256:062892cac3be…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.7] - 2026-10-28

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:baa22e6286bf…` to `sha256:64b99032e218…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.6] - 2026-10-22

### Security

- **`zabbix/zabbix-web-nginx-pgsql:7.0.32-ubuntu` was rebuilt upstream**; the pin moved from `sha256:9058a546d62c…` to `sha256:5a85414cadc6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`zabbix/zabbix-server-pgsql:7.0.32-ubuntu` was rebuilt upstream**; the pin moved from `sha256:89d38cbb8c22…` to `sha256:bdff363914d3…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:c99dd5066e98…` to `sha256:baa22e6286bf…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`zabbix/zabbix-agent2:7.0.32-ubuntu` was rebuilt upstream**; the pin moved from `sha256:dc495d959d09…` to `sha256:2f044a5b6011…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.5] - 2026-10-21

### Changed

- **`zabbix/zabbix-web-nginx-pgsql:7.0.31-ubuntu` moved to `zabbix/zabbix-web-nginx-pgsql:7.0.32-ubuntu`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`zabbix/zabbix-server-pgsql:7.0.31-ubuntu` moved to `zabbix/zabbix-server-pgsql:7.0.32-ubuntu`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`zabbix/zabbix-agent2:7.0.31-ubuntu` moved to `zabbix/zabbix-agent2:7.0.32-ubuntu`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:c961aa287d86…` to `sha256:c99dd5066e98…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

### Fixed

- **PostgreSQL data volume target is configurable** through `ZABBIX_POSTGRES_DATA_PATH`, covering the Docker Official Image path change between PostgreSQL 15–17 (`/var/lib/postgresql/data`) and PostgreSQL 18+ (`/var/lib/postgresql`).

## [1.9.4] - 2026-10-08

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:7e2070cf6ad0…` to `sha256:c961aa287d86…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.3] - 2026-10-06

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:724292da1f2e…` to `sha256:7e2070cf6ad0…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.9.2] - 2026-09-25

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:dfbbb0ad8cab…` to `sha256:724292da1f2e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.9.1] - 2026-09-23

### Fixed

- **CI had never run the restore script.** It carried the database name, user
  and backup directory as literals, wrong for any `.env` that sets them
  differently, and found its containers with a name filter that misses them
  under any `-p` but the default. It now takes every path, name and credential
  from the running backups container, accepts the backup file name as an
  argument, stops the application while it works and starts it again whatever
  happens, and CI runs it: a marker written after a backup must be gone once
  that backup is restored.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.

## [1.9.0] - 2026-09-23

### Changed

- **Zabbix 7.0.30 moved to 7.0.31** across the server, web and agent images, with
  fresh digests. The freshness check found the lag and could not fix it on its
  own, and the reason turned out not to be the one first written here: the check
  reports `is behind its line: pinned 7.0.30, latest in 7.0 is 7.0.31`, and the
  triage that acts on these alarms read one other wording of that sentence.
  Measured across the fleet afterwards, fifty-one alarms matched that wording and
  fifty-one did not, every Traefik pin among them. The parsing was fixed in
  fleet-ops, so the next lag here moves on its own.

  Asked of the registry rather than of release notes, the three images differ
  from their predecessors in one field each — `ZBX_VERSION` `7.0.30` -> `7.0.31`
  — and in nothing else: same user, entrypoint, command, ports, volumes and
  healthcheck. 7.0 stays the pinned line, which is supported until 2027.

## [1.8.1] - 2026-09-19

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:9b1d34adbce1…` to `sha256:dfbbb0ad8cab…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.0] - 2026-09-07

### Added

- **`update.sh`: move between release tags on purpose.** It updates to the latest release (a combination this repository's CI has booted and smoke-tested), refuses to cross a major version unattended, refuses to run over local changes, and names any new required variable before anything has moved. `--dry-run` says what would happen.

  finished backup would have, and it is the newest one, which is exactly what
  the restore script and the end-to-end test pick. Every backup is now written
  to `<name>.partial` and renamed only after the dump succeeds, so the real
  name never exists unless the file behind it is complete. Verified by killing
  a dump in flight: before, the restore path selected a file that failed
  `gzip -t`; after, it finds nothing to select.

## [1.6.0] - 2026-09-04

### Added

- **A shutdown grace period for PostgreSQL.** Docker stops a container with
  SIGTERM and ten seconds, then SIGKILL. That default is not always enough:
  PostgreSQL has a checkpoint to write, MariaDB has InnoDB to flush, and Redis
  saves its dataset on the way out. Killed halfway, the next start does crash
  recovery, and a Redis holding another application's file locks leaves them
  behind for a person to clear by hand. Sixty seconds now, overridable per
  service with `<PREFIX>_STOP_GRACE_PERIOD` in `.env`. The backup sidecar is
  deliberately left alone: its failure mode is a truncated dump file, which a
  longer grace period does not fix.

## [1.5.0] - 2026-09-03

### Added

- **Per-image version overrides.** Every pin in the `x-images` block is
  now `${<PREFIX>_IMAGE_TAG:-repo:${<PREFIX>_IMAGE_VERSION:-tag@sha256:digest}}`.
  Set `<PREFIX>_IMAGE_VERSION` in `.env` to run a different version of one
  image while every other pin stays as tested (Compose pulls that tag
  without a digest), or `<PREFIX>_IMAGE_TAG` to replace the whole
  reference as before. A deployment that sets neither is unchanged. The
  freshness job, the Trivy matrix and the fleet digest automation resolve
  the nested default before reading a pin. Needs Docker Compose v2.5 or
  newer (2022): v2.0 to v2.4 leave the inner `${...}` unexpanded and
  `docker compose up` fails with an invalid reference instead of
  deploying something unexpected.

## [1.4.0] - 2026-09-02

### Security

- **Container hardening.** Every service runs with
  `security_opt: no-new-privileges:true` (no privilege escalation via
  setuid binaries even if a process escapes its initial capability
  set). Infrastructure containers (the reverse proxy, databases,
  caches, backups) drop every Linux capability and add back only what
  their entrypoints need (bind :80/:443, chown a data directory, drop to
  the service user). Application containers keep the default capability
  set: upstream images assume it, and a wrong guess there is a boot loop
  in production, not a hardening win. CI boots the stack under these
  settings on every push.

## [1.3.0] - 2026-09-02

### Added

- **Resource limits on every service, as `.env`-overridable defaults.**
  Each service now carries memory and CPU limits plus reservations
  (`<SERVICE>_MEMORY_LIMIT`, `_CPU_LIMIT`, `_MEMORY_RESERVATION`,
  `_CPU_RESERVATION`, defaults listed in `.env.example`). Set any of
  them in `.env` and the override survives every `git pull`. The
  defaults are what CI boots the stack under, so they are known to be
  enough for a fresh install; raise a limit if a service is OOM-killed
  under your real load (`docker inspect` shows `OOMKilled=true`).

## [1.2.0] - 2026-09-02

### Added

- **`tests/e2e-backup-restore.sh`**: seven end-to-end scenarios against
  the live stack, run by CI on every push and by you locally: the
  required-variable guard fires, a backup is produced, it is a readable
  archive with real dump content (and a readable data `tar.gz` where the
  stack has one), a database outage is reported as `FAILED`, **restore
 replaces database state** (a marker row inserted after the
  baseline backup is gone after restoring it), and pruning removes only
  old files.

## [1.1.0] - 2026-09-02

### Fixed

- **A failed database dump no longer produces a silent, corrupt backup.**
  The old loop piped the dump into `gzip` and only checked `gzip`'s exit
  status, so a dump that failed halfway (database down, wrong password,
  disk full) still left a small `.gz` that looked like a backup. The loop
  now runs with `pipefail`, logs `Database backup OK: <file> (<bytes>
  bytes)` or `Database backup FAILED` per cycle, keeps a failed dump as
  `<file>.failed` for diagnosis, and prunes only its own files. Retention
  set to `0` disables pruning instead of deleting everything.

### Added

- CI now waits for the first backup cycle and proves the produced
  archive is readable and contains a real dump header (plus a readable
  `tar.gz` for the data backup where the stack has one).

## [1.0.0] - 2026-08-31

First semver release. Brings this template to the fleet standard (see
[zabbix-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/zabbix-traefik-letsencrypt-docker-compose)
for the TLS-fronted variant).

### Security

- **Zabbix bumped 6.4.6 → 7.0.30 LTS** (6.4 has been end-of-life since
  2024-12-31; 7.0 is supported until 2029). Server, web, and agent2 move
  together; the server migrates the database schema on first start:
  back up before pulling.
- **All four images pinned by `tag@sha256:digest`.**
- **Credentials untracked from git**: rotate `ZABBIX_DB_PASSWORD` if
  your deployment reused the previously tracked value.

### Changed

- **Image pins live in the compose file as interpolation defaults**
  (`x-images` block); the minimal `.env` is one password. Backup loop
  `$$`-escaped.

### Added

- **Deployment Verification workflow**: shellcheck + actionlint; Trivy
  scans of all four images; weekly `check-pin-freshness` (digest drift +
  LTS-line currency via endoflife.date); deploy-and-test that requires
  the server healthcheck and a working web API (`apiinfo.version`).

### Fixed

- Shellcheck findings in the restore script.

[Unreleased]: https://github.com/heyvaldemar/zabbix-docker-compose/compare/v1.8.1...HEAD
[1.8.1]: https://github.com/heyvaldemar/zabbix-docker-compose/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/heyvaldemar/zabbix-docker-compose/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/heyvaldemar/zabbix-docker-compose/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/heyvaldemar/zabbix-docker-compose/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/heyvaldemar/zabbix-docker-compose/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/heyvaldemar/zabbix-docker-compose/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/heyvaldemar/zabbix-docker-compose/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/heyvaldemar/zabbix-docker-compose/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/heyvaldemar/zabbix-docker-compose/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/heyvaldemar/zabbix-docker-compose/releases/tag/v1.0.0
