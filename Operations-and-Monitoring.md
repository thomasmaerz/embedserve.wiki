# Operations and Monitoring

## Routine checks

1. Verify the systemd unit is active with one process.
2. Call authenticated `/health`; require CUDA and 768 dimensions.
3. Compare `/api/tags` alias and digest with client configuration.
4. Inspect GPU memory and process RSS against the measured baseline.
5. Review status-code counts and restarts without logging headers or bodies.

## Rotation

Generate a new key into a mode-`0600` file under a restrictive umask. Transport it by
file copy or silent stdin-to-file operation. Verify only SHA-256 fingerprints and modes.
Atomically replace files, restart server and clients, and test valid, missing, and wrong
credentials. Keep the old key only for a bounded rollback window.

## Sufficient telemetry

For this trusted-LAN service: systemd state, request latency/status, model load time,
RSS, VRAM, retry count, and error rate are sufficient. Add infrastructure only when an
observed risk justifies it.

On the tested Pascal stack, a preventive process recycle after 50 successful E5 requests
is expected during bulk work. systemd restarts the single process and clients continue
through bounded retries. If host `nvidia-smi` hangs, stop the embedding LXC and reset the
GPU's upstream PCI subordinate bus before restarting; do not run multiple recovery
processes against the wedged device.
