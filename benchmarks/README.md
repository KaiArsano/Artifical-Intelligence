# Benchmarks

Record reproducible measurements against the actual target environment. The initial hardware target is an 8 GB RAM, CPU-first Linux laptop.

Each benchmark record should include hardware and OS details, dependency/model versions, commit SHA, configuration, warm-up procedure, workload, repetitions, measurement method, raw results, summary statistics, errors and interpretation.

Measure at least baseline/peak RAM, model and KV-cache memory, CPU utilization, context effects, tokens per second, database search/indexing latency, solver workloads, consolidation overhead and resource recovery when those components are implemented.

Do not invent targets before baseline measurement. Distinguish measured results from estimates.
