# Performance

Phase 0 measured the existing PyTorch prototype on a Quadro P620, 2 GiB VRAM, PyTorch
`2.4.1+cu121`, sentence-transformers `3.0.1`, and transformers `4.44.2`. Ten warm
synthetic samples were collected per batch.

| Batch | p50 | p95 | Throughput |
|---:|---:|---:|---:|
| 1 | 359 ms | 379 ms | 2.82 vectors/s |
| 8 | 604 ms | 661 ms | 13.21 vectors/s |
| 16 | 896 ms | 982 ms | 17.65 vectors/s |
| 32 | 1,460 ms | 1,819 ms | 21.05 vectors/s |

Resident use was approximately 847 MiB VRAM and 606 MB service memory. Cached model
load took about 3 seconds; the first successful setup load took about 11 seconds.

Promotion requires no unexplained p95 increase or throughput decrease over 15%, no
vector contract failure, and no duplicate model residency. Authentication overhead is
expected to be negligible relative to inference.
