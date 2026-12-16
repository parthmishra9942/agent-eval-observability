# agent-eval-observability

A short learning exercise, not a finished product.

## What is here

Records the steps of an agent run, scores it, and fails a regression run when the score drops.

## What it is not

Scores come from word overlap and tool error checks. No language model acts as judge.

```bash
pip install -r requirements.txt pytest
pytest -q
```

Parth Mishra · [GitHub](https://github.com/parthmishra9942) · [Portfolio](https://parthh.runs-on.dev)
