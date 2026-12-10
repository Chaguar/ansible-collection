# local/chaguar-mldsa.yaml

[`chaguar-mldsa.yaml`](../../local/chaguar-mldsa.yaml) runs the same local network as [`chaguar.yaml`](./chaguar.md), but with post-quantum signatures: every identity issued by Fabric CA uses an ML-DSA-65 key.

Use this inventory to try ML-DSA end to end on one machine: crypto material, genesis block, TLS between Chaguar services, namespace creation, and transactions.

## Table of Contents <!-- omit in toc -->

- [Network Diagram](#network-diagram)
- [Inventory Details](#inventory-details)
- [Differences from chaguar.yaml](#differences-from-chaguaryaml)

## Network Diagram

The topology is the same as [`chaguar.yaml`](./chaguar.md).

![local Chaguar inventory](../../../images/chaguar.drawio.png)

## Inventory Details

All long-running infrastructure services and the load generator run as containers. Ansible connects locally through the environment in [`local/group_vars/all/env.yaml`](../../local/group_vars/all/env.yaml), and deployment state is written below the configured output directory.

This inventory deploys these logical services on the local machine:

- 5 Fabric CA servers and 5 PostgreSQL databases for Fabric CA state.
- 4 orderer groups. Each group has 1 router, 1 consenter, 1 assembler, and 1 batcher.
- 1 committer with validator, verifier, coordinator, sidecar, query service, and PostgreSQL storage.
- 1 Block Explorer server and UI with PostgreSQL storage, streaming blocks from the committer sidecar.
- 1 load generator.
- Monitoring with node exporter, cAdvisor, Prometheus, Grafana, Loki, and Alloy.

## Differences from chaguar.yaml

- `fabric_ca_server_key: mldsa-65` on the Fabric CA servers. The CA keys and every identity they enroll (orderers, committer, `committer-db`, load generator, users, and admins) are ML-DSA-65, so the TLS connections between these services use TLS 1.3 with ML-DSA certificates.
- `openssl_root_ca_cert_path: null` and `openssl_root_ca_private_key_path: null` on the Fabric CA servers. Each CA certificate is self-signed with ML-DSA, so the trust chain is ML-DSA up to the root. Without them, a root CA set with `OPENSSL_ROOT_CA_CERT_PATH` would sign the CA certificates and become the root of trust.
- `openssl_key_type: ML-DSA-65` and no root CA on the Fabric CA databases, so their certificates are self-signed ML-DSA-65. Fabric CA 1.5.24 can connect to them because it is built with Go 1.27.3.
- `block-explorer-db` keeps a self-signed certificate with the default RSA key. Postgres binds SCRAM authentication to TLS with `tls-server-end-point`, which is undefined for ML-DSA certificates, so the Block Explorer cannot log in to a database with an ML-DSA certificate.
- `armageddon_request_max_bytes: 4194304`. ML-DSA certificates are about ten times larger than ECDSA ones, and so are the config transactions that carry them.
- The load generator namespace uses the MSP policy `OR('Org1MSP.member')`, because threshold policies only support ECDSA keys. The load generator signs with its ML-DSA MSP identity (`loadgen_key_scheme: MSP`).
- No PostgreSQL exporter. The released images are built with Go 1.26, which has no ML-DSA support in TLS, or with Go 1.27.4, which no longer advertises ML-DSA for certificates ([golang/go#82536](https://github.com/golang/go/issues/82536)). Either way, the exporter cannot connect to `committer-db`, whose certificate is signed with ML-DSA.

The monitoring services (Prometheus, Grafana, Loki, Alloy, and the node exporter) use self-signed ML-DSA-65 certificates too. Loki 3.x is built with Go 1.26, which has no ML-DSA support in TLS, so this inventory uses the Loki `4.0.0-rc.6` release candidate. Browsers and command-line tools need ML-DSA support to reach these services: Chrome works, while Safari and the macOS system `curl` (LibreSSL) fail the TLS handshake. The macOS Keychain cannot import ML-DSA certificates, so Chrome shows a certificate warning for Grafana: accept it to continue.

Clients built with Go 1.27.4 or 1.27.5 cannot connect to a PostgreSQL server whose certificate is signed with ML-DSA, because these Go versions no longer advertise ML-DSA for certificates in the TLS handshake ([golang/go#82536](https://github.com/golang/go/issues/82536)). Fabric CA 1.5.24 and the committer are built with Go 1.27.3, so they can connect to their ML-DSA databases.
