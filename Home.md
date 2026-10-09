# Embedserve Wiki

Embedserve is an authenticated, compatibility-focused PyTorch embedding service for
trusted-LAN workloads. The current release serves pinned Nomic v1.5 embeddings through
Ollama- and OpenAI-compatible subsets. It preserves SlackQuery's production alias,
digest, native dimension, prefix ownership, and post-processing contract.

## Current release

- Model: `nomic-ai/nomic-embed-text-v1.5`
- Alias: `nomic-embed-text:v1.5`
- Output: raw, unnormalized 768-dimensional vectors
- Authentication: bearer token on every route, including health
- Runtime: one process and one GPU-resident model
- Deployment target: private LAN; public exposure is unsupported

Multi-model Nomic/E5 scheduling and FreeHire's TEI route are planned after the mandatory
Nomic compatibility checkpoint. Pages describing them label planned behavior and do not
claim it exists in the current release.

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
