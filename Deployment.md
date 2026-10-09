# Deployment

## Runtime layout

```text
/opt/embedserve/releases/<commit>/
/opt/embedserve/current -> releases/<commit>
/opt/embedserve/venvs/<commit>/
/opt/embedserve/venv -> venvs/<commit>
/etc/embedserve/embedserve.env
/etc/embedserve/api-key
/var/cache/embedserve/
```

Use Python 3.11 or 3.12. The Quadro P620 path uses PyTorch `2.4.1+cu121` because that
wheel retains `sm_61` kernels. Run one worker only.

The selected virtual environment carries locked HTTP dependencies and a verified pinned
CUDA/model package layer. The key file must be owned by the service user and mode `0600`. The non-secret
environment file pins model, code revision, compatibility digest, batch size, host, and
port. Bind `0.0.0.0` only when approved remote clients require it, then restrict TCP
`11435` by source.

Promote a release by installing to a commit-named directory, syncing the locked
environment, warming and testing it, atomically moving `current`, and restarting the
unit. Preserve the old release and unit before promotion.

Do not set arbitrary systemd memory or CPU limits. Measure peak batch resource use and
leave operating headroom first.
