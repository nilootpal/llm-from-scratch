# LLM from scratch

A GPT-style language model built step by step in PyTorch, one notebook per chapter.

## Setup

```bash
uv sync
uv run jupyter lab ch02.ipynb
```

Without uv (Python 3.10+):

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install torch tiktoken numpy jupyterlab
jupyter lab ch02.ipynb
```
