---
type: Decision
title: Immich upgrade gate
description: A verified non-empty PostgreSQL dump is required before applying an Immich version update.
tags: [immich, upgrade, backup, safety, qnap]
timestamp: "2026-11-27T12:00:00+01:00"
sources:
  - id: guardrails
    resource: https://github.com/jaypee-solutions/deploy-qnap/blob/5ccacd0a11460b4df869662018da0d78c1913c1d/AGENTS.md
    title: "Immich upgrade guardrails"
  - id: release-v310
    resource: https://github.com/immich-app/immich/releases/tag/v3.1.0
    title: "Immich v3.1.0 release notes"
  - id: upgrade-guide
    resource: https://docs.immich.app/install/upgrading/
    title: "Immich upgrade documentation"
  - id: compose-v310
    resource: https://raw.githubusercontent.com/immich-app/immich/v3.1.0/docker/docker-compose.yml
    title: "Immich v3.1.0 Docker Compose"
  - id: release-v342
    resource: https://github.com/immich-app/immich/releases/tag/v3.4.2
    title: "Immich v3.4.2 release notes"
---

# Decision

Do not run [immich-install.yml](https://github.com/jaypee-solutions/deploy-qnap/blob/5ccacd0a11460b4df869662018da0d78c1913c1d/immich-install.yml) for a major or otherwise
risky Immich update until a fresh backup has been created with
[immich-backup.yml](https://github.com/jaypee-solutions/deploy-qnap/blob/5ccacd0a11460b4df869662018da0d78c1913c1d/immich-backup.yml) and its resulting
`immich_db_*.sql.gz` artifact has been verified to be non-empty.[^guardrails]

# Sequence

1. Confirm the intended Immich release and its official database image tag.[^upgrade-guide]
2. Run the [backup workflow](../deployment/backup.md).
3. Verify the new dump's size and timestamp without exposing its contents.
4. Run the install/update playbook.
5. Monitor startup and allow substantial time for `clip_index` and `face_index`
   reindexing on a large library.

# Rationale

A healthy stack and the presence of a VectorChord-compatible database image do
not demonstrate that a restorable backup exists. The deployed image family and
`vector:0.8.1` extension observed on 2026-07-26 mean the pgvecto.rs migration
path was not applicable to that live instance, but live compatibility must be
rechecked for future upgrades.

The latest stable release checked on 2026-08-23 is `v3.1.0`, released on
2026-07-29. It remains within major version `v3`; its listed breaking change is
dropping iOS 14 support.[^release-v310] The official `v3.1.0` compose keeps this deployment's
PostgreSQL/VectorChord image and changes the Valkey digest, so the prepared
change is limited to the Immich version and Valkey image pin.[^compose-v310]

On 2026-10-12 the `v3.1.0` to `v3.3.1` update (`v3.3.1` released 2026-10-08;
no breaking changes listed in `v3.2.0`, `v3.3.0`, or `v3.3.1`) was prepared. The
official `v3.3.1` compose keeps the same PostgreSQL/VectorChord image digest
and changes the Valkey digest and health check. The gate still applies: run
and verify the backup before running the install playbook.

The update was applied the same day. The first `docker compose pull` failed with
a transient registry `toomanyrequests` error (`rc=18`); a retry succeeded. At
20:11 the `immich-server`, `machine-learning`, `postgres`, and `valkey`
containers all reported healthy on `v3.3.1`. The newest dump in the backup
directory was still `immich_db_20260824_064348.sql.gz` (386,481,057 bytes), so
the gate was not satisfied by a fresh pre-upgrade dump and no pre-upgrade
restore point exists. The nightly cron backup also appears not to have produced
dumps since then (`backup.log` last modified 2026-07-28); the cause is not yet
investigated.

On 2026-11-27 the `v3.3.1` to `v3.4.2` update (`v3.4.2` released 2026-11-18[^release-v342]; no
breaking changes listed in `v3.3.3` through `v3.4.2`) was prepared. The official
`v3.4.2` compose keeps the same PostgreSQL/VectorChord image digest, changes the
Valkey digest, and adds `MACHINE_LEARNING_MODEL_REVISION=v2`, which this
deployment adopts. The gate applies: run and verify the backup before running
the install playbook.

The `v3.4.2` update was applied the same day after a verified fresh dump
(`immich_db_20261127_093939.sql.gz`, 396,585,850 bytes, `gzip -t` passed). The
server reported `3.4.2`, all four containers were healthy, and the ML container
ran with `MACHINE_LEARNING_MODEL_REVISION=v2`. The `immich_postgres` logs
showed no `invalid input syntax for type vector` errors in the first hour.

# Related concepts

The [Immich stack](../deployment/stack.md) defines the managed version and image
defaults. The [controller runbook](controller.md) covers local
Ansible/SSH failures that must be resolved before running the backup.

[^guardrails]: [Immich upgrade guardrails](https://github.com/jaypee-solutions/deploy-qnap/blob/5ccacd0a11460b4df869662018da0d78c1913c1d/AGENTS.md)
[^release-v310]: [Immich v3.1.0 release notes](https://github.com/immich-app/immich/releases/tag/v3.1.0)
[^upgrade-guide]: [Immich upgrade documentation](https://docs.immich.app/install/upgrading/)
[^compose-v310]: [Immich v3.1.0 Docker Compose](https://raw.githubusercontent.com/immich-app/immich/v3.1.0/docker/docker-compose.yml)
[^release-v342]: [Immich v3.4.2 release notes](https://github.com/immich-app/immich/releases/tag/v3.4.2)
