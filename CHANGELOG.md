# Changelog

All notable changes to this collection are documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html). See [CONTRIBUTING.md](CONTRIBUTING.md#changelog) for how to add entries.

Releases before 0.13.0 are not listed here; see the [git tags](https://github.com/Chaguar/ansible-collection/tags) for their history.

## [Unreleased]

### Added

- k8s: the orderer's manifests are rendered to files before they are applied, under `k8s_manifests_dir` (default `<remote_node_dir>/k8s`) and, for the Secret, `k8s_manifests_private_dir` (default `<remote_node_dir>/k8s-secret`). Set `k8s_apply: false` to only write the files. The file layout is subject to change.

### Changed

- k8s: disabling the orderer NodePort or LoadBalancer Service now deletes it from the cluster; before, it was left behind.

## [0.13.0] - 2026-12-10

### Added

- ML-DSA (post-quantum) crypto: `fabric_ca_server_key` and `fabric_ca_client_key` pick ECDSA or ML-DSA keys; the openssl role supports `ML-DSA-*` key types ([#440](https://github.com/Chaguar/ansible-collection/pull/440)).
- ML-DSA local example inventory `examples/inventory/local/chaguar-mldsa.yaml` ([#447](https://github.com/Chaguar/ansible-collection/pull/447)).
- `pyroscope` role and the Profiling row of the orderer Grafana dashboard ([#446](https://github.com/Chaguar/ansible-collection/pull/446)).
- Orderer pprof options `orderer_operations_profile_*` ([#429](https://github.com/Chaguar/ansible-collection/pull/429)).
- `armageddon_request_max_bytes` to raise the SmartBFT and batching request limit ([#445](https://github.com/Chaguar/ansible-collection/pull/445)).

### Changed

- **Breaking:** `fabric_ca_server_openssl_curve` is replaced by `fabric_ca_server_key` ([#440](https://github.com/Chaguar/ansible-collection/pull/440)).
- **Breaking:** committer v1.0.9 and loadgen move to `ghcr.io/chaguar`; wipe the sidecar ledger before upgrading ([#445](https://github.com/Chaguar/ansible-collection/pull/445)).
- **Breaking:** PostgreSQL moves from 17.10 to 19.0. PostgreSQL 19 cannot open 17 data directories, so migrate them with `pg_upgrade` before you upgrade. Wiping them instead deletes all stored data ([#447](https://github.com/Chaguar/ansible-collection/pull/447)).
- **Breaking:** orderer and armageddon move to v1.0.13 on `ghcr.io/chaguar`. There is no in-place upgrade: the orderer storage moved to Pebble and the new ledger starts at block 0, so the network must be rebuilt from scratch. The rebuild with `make teardown` and `make wipe` is destructive: it removes every component and its data, including the PostgreSQL and YugabyteDB databases and the Fabric CA servers. Back up anything you want to keep (for example, databases you plan to migrate with `pg_upgrade`) before you start, and follow the upgrade steps in [#429](https://github.com/Chaguar/ansible-collection/pull/429). `make update` does not work: consenters panic with `Failed creating Batch attestation DB` ([#429](https://github.com/Chaguar/ansible-collection/pull/429), [#445](https://github.com/Chaguar/ansible-collection/pull/445)).
- Tool roles move to chaguar-tools v1.0.5 ([#429](https://github.com/Chaguar/ansible-collection/pull/429), [#446](https://github.com/Chaguar/ansible-collection/pull/446)).
- Block explorer moves to `ghcr.io/chaguar/block-explorer:0.1.3` ([#429](https://github.com/Chaguar/ansible-collection/pull/429)).
- Fabric CA moves to 1.5.24 ([#440](https://github.com/Chaguar/ansible-collection/pull/440), [#447](https://github.com/Chaguar/ansible-collection/pull/447)).
- Monitoring and database bumps: Prometheus v3.16.0, Grafana 13.4.0, Alloy v1.22.1, node exporter v1.13.1, Loki 3.7.11, YugabyteDB 2025.2.9.0-b87 ([#447](https://github.com/Chaguar/ansible-collection/pull/447)).
- k8s: orderer and committer mount crypto and config through one projected volume at fixed paths ([#436](https://github.com/Chaguar/ansible-collection/pull/436), [#438](https://github.com/Chaguar/ansible-collection/pull/438)).
- fxconfig: the host that submits a namespace transaction now also creates it ([#429](https://github.com/Chaguar/ansible-collection/pull/429)).
- Default Ansible forks go from 20 to 10 ([#443](https://github.com/Chaguar/ansible-collection/pull/443)).

### Fixed

- fxconfig namespace create and update failed on Docker Desktop with a threshold policy ([#441](https://github.com/Chaguar/ansible-collection/pull/441)).
- k8s: `start` failed with "field is immutable" when it re-applied an existing committer init-db Job ([#437](https://github.com/Chaguar/ansible-collection/pull/437)).
- fxadmin `reconfigure_assembler_port` patched the old assembler port path ([#447](https://github.com/Chaguar/ansible-collection/pull/447)).
- Orderer container healthcheck failed with ML-DSA TLS ([#447](https://github.com/Chaguar/ansible-collection/pull/447)).

[Unreleased]: https://github.com/Chaguar/ansible-collection/compare/0.13.0...HEAD
[0.13.0]: https://github.com/Chaguar/ansible-collection/compare/0.12.3...0.13.0
