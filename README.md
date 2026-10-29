# Revon

[![CI](https://github.com/atharvasheersh/Revon-Model/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/atharvasheersh/Revon-Model/actions/workflows/ci.yml)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

Revon is a Python research prototype for durable structured key/value
versioning. It stores content-addressed versions in a fixed-depth Merkle hash
trie backed by SQLite, and compares versions through operation-log aggregation
or hash-pruned Merkle traversal. Revon-H selects a diff path using an
operation-count threshold over the requested history interval.

- **Version and recover data:** atomic batch commits, retained history and
  historical checkout in memory or a durable SQLite repository.
- **Compare the diff paths:** forced log, forced Merkle and threshold selection
  over the same stored representation.
- **Inspect correctness and costs:** semantic oracles, recorded environments,
  frozen protocols, raw observations and reproducibility tools.
- **Explore the implementation:** dependency-free Python demos and a local
  REST API, with [architecture documentation](docs/architecture/).

The scope is single-writer, linear-history versioning. Branch references,
merging, concurrent writers and a general SQL query engine are outside the
implemented scope. The experiments compare bounded versioning workflows;
they do not establish a generally faster storage engine or an optimal
adaptive switching policy.

Revon is licensed under the [Apache License 2.0](LICENSE).

[Run the demo](#run-the-demo) · 
[Run the tests](#run-the-tests) · [Use the API](#run-the-backend-api)

## Architecture

![Revon architecture showing the frontend, REST API, core, SQLite storage, fixed-depth trie, incremental commits and hybrid diff](docs/architecture/revon-architecture.png)

The frontend connects through the REST API to the Revon core and its durable
SQLite storage. The core supports incremental commits and log or Merkle diffs.

## Run the demo

Requires Python 3.10 or newer and no third-party packages.

```powershell
python -m examples.demo
```

The output shows the root for each version, new/reused nodes, the sharing
percentage, changed keys, and how many identical subtrees the diff skipped.

For a self-checking CLI demonstration that also proves the incremental root is
identical to a clean full rebuild:

```powershell
python -m examples.revon_cli_demo --show-changes
```

Use `--rows`, `--updates`, and `--hybrid-threshold` to change the workload and
observe when Revon-H selects Log or Merkle differencing.

## Verify durable SQLite persistence

Run the complete persistence flow:

```powershell
python -m examples.revon_sqlite_demo --database revon_demo.revon.db --reset
```

The command generates two deterministic CSV states, imports them as versions,
closes the SQLite writer, and launches a separate Python process that:

- reopens the repository;
- verifies every node, changeset, and commit against its content hash;
- checks that `HEAD` references the latest commit;
- checks out both versions; and
- reproduces the version diff.

SQLite is the atomic durable object container. The fixed-depth Merkle trie,
content-addressed commits, and Revon-H diff selection remain Revon logic.

## Run the tests

The core needs no third-party packages; telemetry regression tests require
`psutil`. CI runs this suite on Python 3.10 and 3.14:

```powershell
python -m pip install -r requirements-test.txt
python -m unittest discover -s tests -v
```

## Run the backend API

Start the dependency-free local REST API:

```powershell
python -m revon_api
```

It supports repository creation/opening, JSON or CSV import, atomic mutation
batches, history, checkout, structured comparison, and storage/diff metrics.
The health check is `http://127.0.0.1:8000/api/health`; the OpenAPI index is
`http://127.0.0.1:8000/api/openapi.json`.

See [the backend API guide](docs/api/BACKEND_API.md) for endpoint contracts,
examples, frontend CORS configuration, and the current local-only security
boundary.

## Compare the three versioning models

```powershell
python -m experiments.benchmarks
```

This compares a full-snapshot state model, an operation-log model, and the
Revon-H hybrid model. It reports median incremental commit time, median diff
time, logical serialized storage, and how much work each diff examines.

For a shorter sample run:

```powershell
python -m experiments.benchmarks --sizes 1000,10000 --versions 5 --changes 10
```

## Run the final research comparison

The final reproducible harness compares Snapshot, Log-only, the forced-Merkle
ablation, Revon-H, and a real Dolt CLI adapter. It records raw trial CSV,
summary statistics, a run manifest, storage, memory method, work examined, and
correctness against a shared deterministic oracle.

```powershell
python -m experiments.final_benchmark --profile smoke --warmups 1 --trials 3
```

See [the experiment protocol](experiments/README.md) before interpreting or
publishing results. Generated benchmark directories and raw CSV files are not
committed.

## Try it interactively

```python
from versioned_db import VersionedDatabase

db = VersionedDatabase()
v1 = db.commit({"name": "Revon", "status": "prototype", "users": 10})
v2 = db.apply_changes(v1, puts={"status": "demo-ready"})

print(db.commit_stats[1])
print(db.commit_stats[2])
print(db.diff_versions(1, 2, strategy="hybrid"))
print(db.last_diff_stats)
```

Expected changed-key result:

```text
['status']
```

The core supports both direct in-memory experiments and durable single-file
SQLite repositories. Branch references, merging, and concurrent writers remain
outside the current scope. Commit history, addressed objects, historical
checkout, structured Merkle diffs, operation-log diffs, and adaptive Revon-H
selection are implemented.

## CSV snapshot dry run

Generate 1,000 sample rows, matching SQL history, and an after-change export:

```powershell
python -m examples.csv_snapshot_demo --generate-sample
```

Commit both snapshots and print roots, sharing statistics, changed rows, and
changed columns:

```powershell
python -m examples.csv_snapshot_demo data/users_before.csv data/users_after.csv --table users --primary-key id --sql data/changes.sql
```

For an interactive Python session, import `commit` and `show_diff` from
`examples.csv_snapshot_demo`. Commit the before and after files separately, then call
`show_diff(v1, v2)` when you want to print the comparison. The SQL file is
retained as commit metadata; the actual state diff comes from the two CSV
snapshots.
