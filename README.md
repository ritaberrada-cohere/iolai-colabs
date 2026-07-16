# IOL-AI Colabs

Prompt / format experiments for IOL-AI 2026 baselines. **No competition submissions from here** — iterate on Linguini first, then copy a winning system prompt into Hub `script.py`.

## Open in Colab

| Notebook | Open |
|---|---|
| Tiny Aya prompt grid | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ritaberrada-cohere/iolai-colabs/blob/main/iolai_tiny_aya_prompt_grid.ipynb) |

Direct link:
https://colab.research.google.com/github/ritaberrada-cohere/iolai-colabs/blob/main/iolai_tiny_aya_prompt_grid.ipynb

## Gate before any Hub submit

1. Raw generation contains a `FINAL ANSWERS:` line (or your chosen marker).
2. Parsed answers are ~N short lines (not CoT essays).
3. Linguini EM / chrF look non-trivial on the grid.
4. Only then push `script.py` and submit once.

## Adding notebooks

Drop new `.ipynb` files in this repo and push; use the same Colab URL pattern:
`https://colab.research.google.com/github/ritaberrada-cohere/iolai-colabs/blob/main/<file>.ipynb`
