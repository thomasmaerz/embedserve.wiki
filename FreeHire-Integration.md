# FreeHire Integration

**Status: planned after the mandatory OpenCode restart.** The current release does not
serve E5 or `/embed` and FreeHire must not be pointed at its Nomic route.

The inspected FreeHire contract is:

- model: `intfloat/multilingual-e5-base`, with pipeline identity
  `intfloat/multilingual-e5-base-chunked-v1`;
- endpoint: TEI-compatible `POST /embed`;
- request: `{"inputs": [...]}`;
- response: bare `[[...], ...]` vectors;
- dimension: 768;
- documents: FreeHire-prepared `passage: ` chunks;
- configuration: `EMBED_URL`, `EMBED_API_KEY`, `EMBED_CONCURRENCY`.

FreeHire's full-description semantic vectors are separate from the Meilisearch
`sort=match` canonical-skill vector. Integration will keep those paths separate, add
bounded busy retries, write model/content provenance, run a small canary, and confirm no
mixed-model corpus before staged backfill.

Semantic retrieval is candidate generation only. Geography, date, language,
authorization, liveness, deduplication, and mandatory-requirement gates remain
deterministic and authoritative in the jobsearch workflow.
