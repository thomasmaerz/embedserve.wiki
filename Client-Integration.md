# Client Integration

## SlackQuery

Configure the PyTorch backend, private base URL, API key, model alias, compatibility
digest, and code identity through the client's environment. Never hardcode or commit the
key. SlackQuery sends authentication to health, tags, and embedding routes.

SlackQuery owns this immutable recipe:

1. prepend `search_document: ` to corpus text or `search_query: ` to queries;
2. request raw Nomic vectors from `/api/embed`;
3. require 768 native dimensions;
4. take the first 512 dimensions;
5. L2-normalize the truncated vector.

Validate local and ETL clients with `slackquery embedding-status`, a small embedding
canary, and representative lexical, semantic, and hybrid searches.

## Generic OpenAI clients

Use `/v1` as the base path, the bearer key as the API key, and
`nomic-embed-text:v1.5` as the model. The compatibility is intentionally a subset; do
not assume unrelated OpenAI endpoints exist.
