# Embedserve Wiki

Embedserve is an authenticated, compatibility-focused PyTorch embedding service for
trusted-LAN workloads. It serves pinned Nomic v1.5 and multilingual E5 with exactly one
GPU-resident model. Nomic preserves SlackQuery compatibility; E5 implements FreeHire's
TEI contract.

## Current release

- Model: `nomic-ai/nomic-embed-text-v1.5`
- Alias: `nomic-embed-text:v1.5`
- Output: raw, unnormalized 768-dimensional vectors
- Authentication: bearer token on every route, including health
- Runtime: starvation-safe handoff and one GPU-resident model
- Deployment target: private LAN; public exposure is unsupported

FreeHire semantic candidate retrieval is an isolated ETL-loopback service. It remains a
recall channel and cannot override jobsearch's deterministic blocker gates.

## Start here

- [Architecture](Architecture)
- [API Contracts](API-Contracts)
- [Model Lifecycle and Scheduling](Model-Lifecycle-and-Scheduling)
- [Deployment](Deployment)
- [Client Integration](Client-Integration)
- [FreeHire Integration](FreeHire-Integration)
- [Operations and Monitoring](Operations-and-Monitoring)
- [Performance](Performance)
- [Security](Security)
- [Troubleshooting](Troubleshooting)
- [Rollback and Recovery](Rollback-and-Recovery)

Repository: <https://github.com/thomasmaerz/embedserve>
