# Benchmark results

Measured 2026-11-04 on Ubuntu 26.04.1 LTS, kernel 7.0.0-1017-azure, 4 CPUs, 15.6 GB RAM, Docker 29.4.2, 3 runs of load and build, 20 starts.

| Metric | `main` (6f89f3f) |
| --- | ---: |
| **Image size**, gzipped | 3.3 MB |
| **Build time**, uncached | 11.0 s |
| **Startup**, process start to first 200 | 87 ms |
| **RAM** idle (RSS) | 6.7 MB |
| RAM peak (`VmHWM`) | 39.0 MB |
| **Throughput**, static file, 64 connections | 16,851 rps |
| Throughput, cached API, 1 connection | 2,068 rps |
| **Code** in `backend/` and `Dockerfile`, lines | 164 |
| Code, non-whitespace characters | 4,239 |

Medians. Percentages and factors are relative to `main`.

## API output compared with the expected one

- `main`: 55 hosts, as expected
