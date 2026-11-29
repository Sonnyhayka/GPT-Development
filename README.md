# GPT-Development

My workspace for building GPT-style models from scratch, starting with a small autograd engine (micrograd). It's early: the only notebook so far, `main/micrograd_from_scratch.ipynb`, is still empty.

## Setup

Needs Python 3.13 and [uv](https://docs.astral.sh/uv/). This installs PyTorch, TensorFlow, scikit-learn, pandas and Jupyter, so it takes a while.

```bash
uv sync
uv run jupyter lab
```

Then open `main/micrograd_from_scratch.ipynb`.
