# Model Lifecycle and Scheduling

## Startup

Startup validates an exact model ID and alias, loads pinned weights and reviewed remote
code, sets the 2048-token limit, confirms 768 dimensions, and opens the listener. The
Nomic stays resident until a bounded alternate handoff. One Uvicorn worker and one
inference lock prevent duplicate loads and unsafe concurrent use.

Model weight revision, remote-code revision, and SlackQuery compatibility digest are
separate identities. The digest remains stable for stored-generation compatibility; it
is not used to download model weights.

## Single-resident Nomic/E5

The coordinator uses synchronized states comparable to `EMPTY`, `LOADING`,
`READY`, `SERVING`, `SWITCH_RESERVED`, `UNLOADING`, and `DEGRADED`. Exactly one model
may own GPU memory. Alternate-model requests receive retryable `503 MODEL_BUSY` replies
while active work drains.

Fairness requires bounded alternate intent and switch reservation on the server. Client
retries alone are insufficient because continuous same-model traffic can starve the
alternate model. Abandoned intents and reservations must expire; load failure and
cancellation must not leak active counters.

Unload removes model references, synchronizes CUDA, runs garbage collection, clears the
allocator cache and checks residual bytes before loading the alternate model. Tests cover
both directions, starvation, expiry, load failure, cancellation, timeout and restart.
