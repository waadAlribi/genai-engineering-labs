# NLP Data Loader: Batching, Padding and Sorting

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/waadAlribi/genai-engineering-labs/blob/main/10-genai-architecture/03-data-loader/data_loader.ipynb)

A PyTorch data pipeline for variable-length text: custom `Dataset`, `DataLoader`, and a `collate_fn` that tokenizes, numericalizes and pads each batch.

## Experiment: sorting by length
| Batching (French corpus, batch size 4) | Padding tokens | Share |
|---|---|---|
| Original order | 95 of 358 | 27% |
| Sorted by length | 9 of 272 | 3% |

Sorting before batching removed most of the padding, so less compute is spent on empty positions.

## Also shown
- `batch_first=True` gives `[batch, seq_len]`; the default gives `[seq_len, batch]`
- Why the default collate fails on sentences of different lengths

## Tech
Python · PyTorch (no `torchtext`, which is no longer developed)
