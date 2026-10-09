# Security

Embedserve targets a trusted, low-consequence LAN. Controls are intentionally small and
direct:

- bearer authentication on every route;
- mode-`0600` key files outside Git;
- constant-time key comparison;
- exact model and alias allowlist;
- pinned weights, reviewed remote code, and dependencies;
- request body, batch, text, dimension, and format limits;
- one unprivileged service process;
- source-host network restriction;
- no header, key, or request-text logging.
- ETL semantic candidate service bound only to loopback.
- sanitized inference/model-load failures without stack traces or inputs.

Plain HTTP is accepted only inside the isolated trusted LAN. Add TLS or a VPN before the
route crosses an untrusted network. Authentication does not protect a plaintext bearer
key from passive interception.

`trust_remote_code=True` is required by Nomic. The risk is controlled by an immutable
reviewed code revision, not by disabling provenance checks.

Public unauthenticated access, committed credentials, arbitrary model loading, secret
logging, and unpinned remote code are unacceptable.
