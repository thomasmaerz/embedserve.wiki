# Architecture

```mermaid
flowchart LR
  SQ[SlackQuery] -->|Bearer + Ollama shape| FW[LAN source restriction]
  FH[FreeHire] -->|Bearer + TEI shape| FW
  OA[OpenAI-compatible client] -->|Bearer + OpenAI shape| FW
  FW --> AUTH[Constant-time bearer middleware]
  AUTH --> V[Limits + exact model allowlist]
  V --> S[Fair intent + switch reservation]
  S --> L[Single inference lock]
  L --> N[Pinned Nomic encoder]
  L --> E[Pinned E5 encoder]
  N --> G[Exactly one GPU-resident model]
  E --> G
```

## Responsibility split

| Component | Responsibility |
|---|---|
| Client | task prefix, request batching, deadlines, post-processing |
| Auth middleware | reject missing, malformed, and incorrect credentials before work |
| HTTP adapter | body limits, model allowlist, protocol response shape |
| Encoder | pinned revisions, 2048-token cap, raw FP32 output, dimension check |
| systemd | one process, restart, unprivileged account, cache permissions |
| Network policy | approved source hosts and trusted-LAN boundary |

SlackQuery owns `search_document: ` and `search_query: `, first-512 Matryoshka
truncation, and L2 normalization. Moving those operations server-side would change the
generation recipe and is prohibited without a corpus migration.

The scheduler blocks fresh old-model admissions after alternate intent, expires abandoned
reservations, shields switching from claimant cancellation, restores the previous model
after load failure where possible, and enforces a minimum residency window.

The editable draw.io source is in
[`docs/architecture.drawio`](https://github.com/thomasmaerz/embedserve/blob/main/docs/architecture.drawio).
