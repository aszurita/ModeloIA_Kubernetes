# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

RCAEval is a benchmark framework for **Root Cause Analysis (RCA) in microservice systems**. It bundles 9 datasets (735 failure cases) and 15+ reproducible RCA baseline methods covering metric-based, trace-based, graph-based, and causal inference approaches.

## Environment Setup

There are **two separate Python environments** — the correct one depends on which methods you're working with:

```bash
# Default mode — Python 3.12, covers most methods (BARO, CIRCA, MicroCause, etc.)
python3.12 -m venv env
. env/bin/activate
pip install -e .[default]

# RCD mode — Python 3.8 ONLY, required for RCD, HT, E-Diagnosis, TORAI
python3.8 -m venv env-rcd
. env-rcd/bin/activate
pip install -e .[rcd]
bash script/link.sh  # symlinks RCD source into the package
```

System dependencies needed before `pip install`: `build-essential libxml2-dev python3-tk graphviz`

## Commands

```bash
# Run a benchmark method on a dataset
python main.py --method baro --dataset re2-tt

# Smoke test (fast, downloads minimal data)
python main.py --method baro --dataset online-boutique --test

# Run tests (default environment)
pytest tests/test.py tests/test_parser_eventtemplate.py tests/test_parser_logtemplate.py tests/test_parser_utils.py

# Run a single test
pytest tests/test.py::test_basic

# Run RCD-specific tests (Python 3.8 env only)
pytest tests/test_rcd.py
```

## Architecture

### Entry Point

[main.py](main.py) is the benchmark runner (~400 lines). It:
1. Parses `--method` and `--dataset` arguments
2. Downloads the specified dataset via `RCAEval/utility/__init__.py`
3. Iterates over failure cases, loads telemetry, runs the RCA method, evaluates results
4. Reports `AC@k` and `Avg@k` metrics per fault type

### Core Package Layout

- **[RCAEval/e2e/](RCAEval/e2e/)** — One file per RCA method (e.g., `baro.py`, `circa.py`, `rcd.py`). Each exposes a callable that accepts time-series data and returns a ranked list of root cause candidates. Python-version guards at the top of [\_\_init\_\_.py](RCAEval/e2e/__init__.py) control which methods are importable in which environment.
- **[RCAEval/benchmark/](RCAEval/benchmark/)** — `evaluation.py` computes `AC@k`/`Avg@k`; `metrics.py` contains supporting metric utilities.
- **[RCAEval/classes/](RCAEval/classes/)** — `data.py` defines the `DataLoader` abstract interface; `graph.py` defines `Node` (entity–metric pair) and `Graph`.
- **[RCAEval/io/time_series.py](RCAEval/io/time_series.py)** — Time-series preprocessing shared across methods.
- **[RCAEval/utility/](RCAEval/utility/)** — Dataset download helpers and visualization utilities.
- **[RCAEval/graph_construction/](RCAEval/graph_construction/)** and **[RCAEval/graph_heads/](RCAEval/graph_heads/)** — Graph building and analysis primitives used by graph-based methods.
- **[RCAEval/logparser/](RCAEval/logparser/)** — Log parsing utilities.

### Adding a New Method

See [docs/EXTENDING.md](docs/EXTENDING.md). The minimal steps are: add a file in `RCAEval/e2e/`, register it in `e2e/__init__.py`, and wire it into `main.py`'s method dispatch table.

### Datasets

Available dataset identifiers (passed to `--dataset`): `online-boutique`, `sock-shop-1`, `sock-shop-2`, `train-ticket`, `re1-*`, `re2-*`, `re3-*`, `torai-*`. Datasets are downloaded on first use to a local cache.

## Key Constraints

- **RCD/HT/E-Diagnosis require Python 3.8** — they depend on packages incompatible with 3.12. The CI matrix tests both environments separately.
- The `test_basic` test downloads data on first run; it is slow the first time but cached afterward.
- CircleCI runs a daily scheduled build against `re2-ss` to catch regressions.
