# Update Log

## 2026-12-16

* **Migration**: Updated all six concepts to OKF v0.3 with named sources and
  footnotes, refreshed the indexes and links, and retained legacy timestamps.

## 2026-11-27

* **Update**: Prepared the Immich `v3.3.1` to `v3.4.2` update with the new
  Valkey digest in the [stack concept](deployment/stack.md).
* **Creation**: Added ADR 0004 adopting `MACHINE_LEARNING_MODEL_REVISION=v2`;
  documented in the [stack concept](deployment/stack.md).
* **Update**: Deployed Immich `v3.4.2` after a verified 396,585,850-byte
  pre-upgrade dump; all four containers healthy, ML revision `v2` active, no
  `invalid input syntax for type vector` errors (see the
  [upgrade gate](operations/upgrade-gate.md) and
  [backup workflow](deployment/backup.md)).

## 2026-10-12

* **Update**: Recorded the applied `v3.3.1` upgrade, the transient pull failure,
  and the missing fresh pre-upgrade dump in the
  [upgrade gate](operations/upgrade-gate.md).
* **Update**: Prepared the Immich `v3.1.0` to `v3.3.1` update with the new
  Valkey digest and health check in the [stack concept](deployment/stack.md).
* **Creation**: Documented the TruffleHog and ansible-lint workflows and lint
  baseline in the [CI checks runbook](operations/ci-checks.md).
* **Creation**: Recorded the live QuObjects TLS source, DNS, and blocked
  certificate-automation decision in the [HTTPS runbook](operations/quobjects-https.md).
* **Update**: Recorded the `10.10.0.10` DNS change and the additive DNS-01
  proxy design with pinned QuObjects upstream verification in the
  [HTTPS runbook](operations/quobjects-https.md).
* **Update**: Verified the live Let's Encrypt SAN/chain on port 8443 and
  documented the pending k0s and first-renewal checks in the
  [HTTPS runbook](operations/quobjects-https.md).

## 2026-08-24

* **Update**: Recorded the Ansible module-result deserialization caveat and
  verified the successful 369M backup artifact in the
  [controller runbook](operations/controller.md).

## 2026-08-23

* **Update**: Prepared the Immich `v3.0.3` to `v3.1.0` update and refreshed the
  pinned Valkey digest in the [stack concept](deployment/stack.md).
* **Creation**: Established the initial knowledge bundle for the Immich stack,
  backup workflow, controller behavior, and upgrade gate.
* **Creation**: Added repository-local operating guidance in `AGENTS.md`.
