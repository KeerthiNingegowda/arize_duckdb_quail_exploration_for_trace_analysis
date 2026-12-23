# arize_duckdb_exploration_for_trace_analysis

A quick exploration of DuckDB, Arize Phoenix and Quail for analyzing agent traces.

<b> Medium blog :- </b> TBD

## Motivation

Not to test every single tool that is out there. But to understand what tools answer what questions each tool helps you to answer

<img src="./images/traces_tools.png">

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

TRAIL has 2 datasets - SWE bench and GAIA. For purposes of exploration, I will be sticking with GAIA as is more relatable and less subjective.

For context, GAIA benchmakr from a low-key research assistant domain that can do open-world searches like read your files, web browse and so on and give a summarized answer to you

## Setup - already added duckdb and arize phoenix
Requires Python 3.12+ and [uv](https://docs.astral.sh/uv/).

```
uv sync
```

## Citation

```bibtex
@misc{deshpande2025trail,
      title={TRAIL: Trace Reasoning and Agentic Issue Localization},
      author={Darshan Deshpande and Varun Gangal and Hersh Mehta and Jitin Krishnan and Anand Kannappan and Rebecca Qian},
      year={2025},
      eprint={2505.08638},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2505.08638},
}
```

