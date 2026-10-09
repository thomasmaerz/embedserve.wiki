# Model Lifecycle and Scheduling

## Current: static Nomic

Startup validates an exact model ID and alias, loads pinned weights and reviewed remote
code, sets the 2048-token limit, confirms 768 dimensions, and opens the listener. The
model stays resident until process exit. One Uvicorn worker and one inference lock
prevent duplicate loads and unsafe concurrent use.

Model weight revision, remote-code revision, and SlackQuery compatibility digest are
separate identities. The digest remains stable for stored-generation compatibility; it
is not used to download model weights.

## Planned: single-resident Nomic/E5

Post-checkpoint work will add synchronized states comparable to `EMPTY`, `LOADING`,
`READY`, `SERVING`, `SWITCH_RESERVED`, `UNLOADING`, and `DEGRADED`. Exactly one model
may own GPU memory. Alternate-model requests receive retryable `503 MODEL_BUSY` replies
while active work drains.

Fairness requires bounded alternate intent and switch reservation on the server. Client
retries alone are insufficient because continuous same-model traffic can starve the
alternate model. Abandoned intents and reservations must expire; load failure and
cancellation must not leak active counters.

This scheduler is not present in the current release.
