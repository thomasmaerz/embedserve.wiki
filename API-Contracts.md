# API Contracts

Every route requires `Authorization: Bearer <key>`. Authentication failures return
`401` and `WWW-Authenticate: Bearer`.

## Routes

| Route | Compatibility | Result |
|---|---|---|
| `GET /health` | Embedserve | model, revisions, digest, device, GPU, dimension |
| `GET /api/tags` | Ollama subset | one allowlisted model and compatibility digest |
| `POST /api/embed` | Ollama subset | `{model, embeddings}` |
| `GET /v1/models` | OpenAI subset | one model entry |
| `POST /v1/embeddings` | OpenAI subset | indexed data and usage estimate |
| `POST /embed` | TEI subset | bare normalized E5 vectors |

`/api/embed` accepts one string or a non-empty string array. It accepts
`truncate=true`, ignores `keep_alive`, accepts only 768 dimensions and float encoding,
and rejects every model except `nomic-embed-text:v1.5`.

Alternate-model requests return `503 MODEL_BUSY` with `Retry-After`, loaded/requested
model keys, bounded scheduler state and `retryable=true`. `429` remains rate limiting.

## Limits

- 2,000,000 body bytes
- 256 Nomic items or 32 E5 items
- 1,000,000 aggregate characters
- 768 native dimensions

E5 receives client-owned `passage: ` or `query: ` text, applies its 512-token limit,
normalizes, and returns native 768-dimensional vectors.
