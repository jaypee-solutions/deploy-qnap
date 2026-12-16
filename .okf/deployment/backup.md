---
type: Runbook
title: Immich PostgreSQL backup workflow
description: The role generates a compressed pg_dumpall backup script and schedules it nightly on the QNAP.
tags: [immich, backup, postgres, qnap, recovery]
timestamp: "2026-11-27T12:00:00+01:00"
sources:
  - id: backup-play
    resource: https://github.com/jaypee-solutions/deploy-qnap/blob/5ccacd0a11460b4df869662018da0d78c1913c1d/immich-backup.yml
    title: "On-demand backup playbook"
  - id: schedule
    resource: https://github.com/jaypee-solutions/deploy-qnap/blob/5ccacd0a11460b4df869662018da0d78c1913c1d/roles/immich/tasks/cron.yml
    title: "Nightly backup schedule"
  - id: script
    resource: https://github.com/jaypee-solutions/deploy-qnap/blob/5ccacd0a11460b4df869662018da0d78c1913c1d/roles/immich/templates/immich-backup.sh.j2
    title: "Backup script template"
  - id: defaults
    resource: https://github.com/jaypee-solutions/deploy-qnap/blob/5ccacd0a11460b4df869662018da0d78c1913c1d/roles/immich/defaults/main.yml
    title: "Immich role defaults"
  - id: guardrails
    resource: https://github.com/jaypee-solutions/deploy-qnap/blob/5ccacd0a11460b4df869662018da0d78c1913c1d/AGENTS.md
    title: "Deployment guardrails"
---

# Entry points

The [on-demand backup playbook](https://github.com/jaypee-solutions/deploy-qnap/blob/5ccacd0a11460b4df869662018da0d78c1913c1d/immich-backup.yml) executes
`/share/Container/immich/immich-backup.sh` by default.[^backup-play] The role also installs a
QNAP cron entry at `03:00`, appending output to `backup.log` in the backup
directory.[^schedule]

# Artifact

The generated [backup template](https://github.com/jaypee-solutions/deploy-qnap/blob/5ccacd0a11460b4df869662018da0d78c1913c1d/roles/immich/templates/immich-backup.sh.j2)
creates a file named `immich_db_YYYYMMDD_HHMMSS.sql.gz` under
`immich_backup_dir`. It runs `pg_dumpall --clean --if-exists` inside the
`immich_postgres` container, streams the dump through `gzip`, and deletes
matching files older than `immich_backup_keep_days` (seven days by default).[^defaults]

The shell script uses `set -euo pipefail` and a non-TTY Docker exec so pipeline
failures are not silently converted into successful-looking empty artifacts.[^script]

# Verification

Before an upgrade, execute the playbook and verify that a newly created dump is
non-empty. Report its path, size, and timestamp only; never print or copy its
contents. A running database container, a pinned image, or a configured cron
entry does not establish that a restorable backup exists.[^guardrails]

A readiness check on 2026-07-26 found the managed backup directory empty and no
`immich-backup` cron entry on the live QNAP. That is historical evidence only;
recheck the live target before relying on the backup workflow.

Before the `v3.3.1` to `v3.4.2` upgrade on 2026-11-27, the on-demand playbook
produced `immich_db_20261127_093939.sql.gz` (396,585,850 bytes, written
2026-11-27 09:44 on the QNAP, `gzip -t` passed). The install playbook then
re-created the `03:00` cron entry (reported `changed`, so it was missing or
different); `backup.log` shows its last successful nightly runs on
2026-07-28 and 2026-10-13. Confirm the next nightly run produced a dump.

# Related concepts

The backup is a prerequisite of the [upgrade gate](../operations/upgrade-gate.md).

[^backup-play]: [On-demand backup playbook](https://github.com/jaypee-solutions/deploy-qnap/blob/5ccacd0a11460b4df869662018da0d78c1913c1d/immich-backup.yml)
[^schedule]: [Nightly backup schedule](https://github.com/jaypee-solutions/deploy-qnap/blob/5ccacd0a11460b4df869662018da0d78c1913c1d/roles/immich/tasks/cron.yml)
[^script]: [Backup script template](https://github.com/jaypee-solutions/deploy-qnap/blob/5ccacd0a11460b4df869662018da0d78c1913c1d/roles/immich/templates/immich-backup.sh.j2)
[^defaults]: [Immich role defaults](https://github.com/jaypee-solutions/deploy-qnap/blob/5ccacd0a11460b4df869662018da0d78c1913c1d/roles/immich/defaults/main.yml)
[^guardrails]: [Deployment guardrails](https://github.com/jaypee-solutions/deploy-qnap/blob/5ccacd0a11460b4df869662018da0d78c1913c1d/AGENTS.md)
