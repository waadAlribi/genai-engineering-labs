# Transformer Chatbot: Comparing Hugging Face Models

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/waadAlribi/genai-engineering-labs/blob/main/10-genai-architecture/01-chatbot-lab/chatbot.ipynb)

A chatbot built on pretrained transformer models from Hugging Face, with a side-by-side comparison of a conversational model and two instruction-tuned models.

## What it does
- Loads encoder-decoder (seq2seq) models with `AutoTokenizer` and `AutoModelForSeq2SeqLM`
- One reusable `chat(model_name)` function that works with any seq2seq model
- Sends the same prompts to three models and shows the answers in one table

## Models compared
| Model | Size | Trained for |
|---|---|---|
| `facebook/blenderbot-400M-distill` | 400M | Conversation |
| `google/flan-t5-base` | ~250M | Instructions |
| `google/flan-t5-small` | ~80M | Instructions |

## Results
_Add a screenshot of the comparison table here, and 2–3 lines on what you noticed._

## How it works
```
text → tokenizer.encode → model.generate → tokenizer.decode → reply
```

## Tech
Python · PyTorch · Hugging Face Transformers · pandas · Google Colab

## Context
Built while studying *Generative AI and LLMs: Architecture and Data Preparation* (IBM, Coursera), extended with a reusable chat function and a model comparison.
