# Rollback and Recovery

## Release and unit

Stop new jobs, repoint `/opt/embedserve/current` to the previous tested release, restore
the prior unit if necessary, run `systemctl daemon-reload`, restart, and verify health,
tags, a synthetic fixture, VRAM, and logs.

## Key

Restore the previous server and client key files atomically, compare fingerprints,
restart all participants, and test valid/missing/incorrect credentials. Never make the
service unauthenticated to simplify rollback.

## SlackQuery

Restore the previous client environment artifact, restart local or ETL processes, run
embedding status, then compare representative lexical, semantic, and hybrid searches.
The frozen source inside SlackQuery is provenance, not the deployable rollback artifact.

## Future FreeHire rollback

Restore the prior `EMBED_URL` and key configuration. Isolate or delete only rows carrying
the aborted model/content provenance. A partial E5 backfill must never be relabeled or
mixed with Nomic vectors.
