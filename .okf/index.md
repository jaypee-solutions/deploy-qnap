---
okf_version: "0.3"
title: deploy-qnap Knowledge Bundle
description: Consult these deployment and operations notes before changing Immich, QuObjects HTTPS, or CI for the QNAP.
---

# deploy-qnap Knowledge Bundle

This bundle documents the Ansible-managed Immich deployment and its operational
guardrails. Read the concepts below before changing deployment or upgrade
behavior.

# Deployment

* [Immich stack on QNAP](deployment/stack.md) - Ansible deploys an Immich server, machine-learning service, Valkey, and PostgreSQL stack on the QNAP.
* [Immich PostgreSQL backup workflow](deployment/backup.md) - The role generates a compressed pg_dumpall backup script and schedules it nightly on the QNAP.

# Operations

* [Ansible controller and QNAP SSH behavior](operations/controller.md) - Repository-local Ansible settings account for the QNAP shell and recent macOS OpenSSH behavior.
* [Immich upgrade gate](operations/upgrade-gate.md) - A verified non-empty PostgreSQL dump is required before applying an Immich version update.
* [QuObjects HTTPS and certificate provenance](operations/quobjects-https.md) - Live QTS and QuObjects certificate behavior, DNS, and prerequisites for verifiable S3 TLS.
* [CI checks](operations/ci-checks.md) - GitHub Actions run TruffleHog secret scanning and ansible-lint on pull requests and main.
