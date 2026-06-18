# Benchmark Methodology

## What is measured

The gateway perf suite tracks, at minimum:

- **Throughput** — operations/second for indexing and search paths.
- **Latency** — `p50` / `p95` / `p99` for query/search and tool-execution paths.
- **Token accounting** — input/output token counts on LLM-backed paths, where applicable.

Exact metric definitions track the harness in the main repo ([`packages/gateway/src/perf`](https://github.com/nimbus-agent/Nimbus/tree/main/packages/gateway/src/perf)); when a metric is added or changed there, this document is updated to match.

## Runner matrix

Benchmarks run across the same three first-class platforms Nimbus supports — Windows, macOS, and Linux — each registered as its own Bencher testbed. Per-runner charts matter because absolute numbers are not comparable across OS/hardware; the meaningful signal is the **trend within a single runner**.

## Gate semantics

There are two layers, and only one of them blocks:

1. **In-code `gateClass` comparator — authoritative / blocking.** The perf suite classifies each run against a threshold and fails CI in the main repo on a real regression. This is the sole gate.
2. **Bencher Cloud + `github-action-benchmark` — advisory / observational.** Trend ingest and charts provide visibility (throughput/token surfaces over time) but never block a merge. Every advisory step is `continue-on-error`.

## Regression vs noise

- A single point crossing the `gateClass` threshold is treated as a regression and investigated.
- Movement inside the historical noise band for that runner is expected variance, not a regression.
- Because runners differ, **never compare a number on one OS to a number on another** — compare each runner to its own history.
