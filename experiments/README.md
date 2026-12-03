# Benchmarking Revon

Run the versioning-model comparison from the repository root.

```powershell
python -m experiments.benchmarks --sizes 1000,10000 --versions 5 --changes 10
```

Run the end-to-end harness on a small deterministic workload.

```powershell
python -m experiments.final_benchmark --profile smoke --warmups 1 --trials 3
```

The harness compares snapshot, log-based, forced Merkle, and hybrid differencing. Install Dolt and add it to your PATH to include the Dolt adapter. Each run writes raw timings, a summary, and a manifest under the ignored output directory.
