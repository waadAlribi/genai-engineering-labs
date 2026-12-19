# Tokenization: Word, Character and Subword Compared

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/waadAlribi/genai-engineering-labs/blob/main/10-genai-architecture/02-tokenization/tokenization.ipynb)

How text becomes tokens, and how four real tokenizers differ on the same paragraph.

## What it covers
| Method | Tool | Trade-off |
|---|---|---|
| Word-based | NLTK, spaCy | Keeps meaning, large vocabulary |
| Character-based | Python | Tiny vocabulary, little meaning per token |
| Subword: WordPiece | BERT (`##`) | Common words whole, rare words split |
| Subword: Unigram + SentencePiece | XLNet (`▁`) | Same idea, marks spaces instead |

It also builds a vocabulary with `<bos>`, `<eos>`, `<pad>` and `<unk>` in plain Python, and compares NLTK, spaCy, BERT and XLNet on token count, unique tokens and speed.

## Tech
Python · NLTK · spaCy · Hugging Face Transformers · pandas
