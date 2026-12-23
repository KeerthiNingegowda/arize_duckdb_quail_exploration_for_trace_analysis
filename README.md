# arize_duckdb_exploration_for_trace_analysis

A quick exploration of DuckDB, Arize Phoenix and Quail for analyzing agent traces.

## Motivation




## Dataset used for analysis

TRAIL(Trace Reasoning and Agentic Issue Localization) benchmark dataset. More info cna be found at - https://github.com/patronus-ai/trail-benchmark . Huge thanks to authors for making it opensource

Download the dataset
```
git clone --depth 1 https://github.com/patronus-ai/trail-benchmark.git
```

Note:- The above download is a git folder and for the purposes of this exploration it has been nested as a git submodule. I have no plans of updataing this folder going forward

Add to your working git repo using 
```
git submodule add ./trail-benchmark
```

## Setup

Requires Python 3.12+ and [uv](https://docs.astral.sh/uv/).

```
uv sync
```

