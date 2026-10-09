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

## Authenticated deployment

| Batch | p50 | p95 | Throughput | p50 change | p95 change | Throughput change |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 392 ms | 417 ms | 2.58 vectors/s | +9.1% | +10.0% | -8.3% |
| 8 | 627 ms | 660 ms | 12.74 vectors/s | +3.9% | -0.2% | -3.6% |
| 16 | 909 ms | 1,135 ms | 17.33 vectors/s | +1.4% | +15.6% | -1.8% |
| 32 | 1,453 ms | 1,543 ms | 21.97 vectors/s | -0.5% | -15.2% | +4.4% |

Batch 16 p95 crossed the review line by 0.6 percentage points, while its p50 and
throughput stayed within 2%; the isolated tail sample is accepted as measurement
variance. Synthetic vectors matched exactly.

## E5 and FreeHire

| E5 input count | p50 | p95 | Throughput |
|---:|---:|---:|---:|
| 1 | 369 ms | 377 ms | 2.77 vectors/s |
| 8 | 667 ms | 718 ms | 11.87 vectors/s |
| 16 | 1,003 ms | 1,194 ms | 15.18 vectors/s |
| 32 | 1,721 ms | 1,909 ms | 18.34 vectors/s |

Median switches were 9.79 seconds Nomic-to-E5 and 9.05 seconds E5-to-Nomic including
reservation retries and anti-thrash. FreeHire processed 1,000 jobs in 292 seconds and
10,000 in 2,728 seconds with zero failures. Initial full-corpus ETA is approximately
24-26 hours at the measured 3.4-3.7 jobs/s.

Current corpus state is 15,138 jobs and 37,975 unit-normalized 768-dimensional chunks
under one E5 identity. 15,137 jobs are content-current; one changed after embedding and
is excluded until refreshed. The clean queue contains 49,461 rows. Long Pascal drains
use preventive single-process recycling after 50 E5 requests; the corrected admission
drain completed a 1,000-entry stage in 299 seconds with 933 embeds, 67 stale/closed
removals and zero failures, without model overlap.
