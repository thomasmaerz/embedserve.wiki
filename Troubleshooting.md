# Troubleshooting

| Symptom | Check | Resolution |
|---|---|---|
| `401` | key fingerprints and client restart | restore matching mode-`0600` files |
| key-file rejection | group/world permission bits | correct owner and mode |
| CUDA required | driver, device mapping, wheel | restore tested `sm_61` CUDA wheel |
| model revision error | cache/config drift | restore pinned commits |
| digest mismatch | SlackQuery generation config | restore compatibility digest |
| dimension mismatch | wrong model/upstream drift | stop; never coerce output |
| cold latency | model/cache/CUDA initialization | wait for authenticated health |
| `413` | batch/body size | reduce caller batch first |
| GPU OOM | duplicate PID or peak batch | enforce one worker, lower measured batch |
| timeout | bind, route, firewall | repair private connectivity |

Use unit logs for stack and startup errors, but do not enable header or body logging.
