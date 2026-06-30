# Transformers

A practical collection of Google Colab notebooks for learning Transformers from the basics to modern large language models.

The goal is to keep the explanations simple, show the important ideas in code, and make every notebook easy to run without local setup. This repository will cover both the theory behind Transformers and hands-on implementation with PyTorch and Hugging Face.

## What this repository will cover

- Transformer foundations: embeddings, positional encoding, attention, and masking
- Building the original Transformer architecture from scratch
- Encoder-only, decoder-only, and encoder-decoder models
- Tokenization and vocabulary construction
- Pretraining objectives such as causal language modeling and masked language modeling
- Fine-tuning models for common NLP tasks
- Parameter-efficient fine-tuning with LoRA and QLoRA
- Instruction tuning and preference alignment
- Inference, decoding strategies, evaluation, and optimization
- Retrieval-augmented generation and practical LLM applications

## Notebook roadmap

### 1. Foundations

- Introduction to Transformers
- Text preprocessing and tokenization
- Word and positional embeddings
- Scaled dot-product attention
- Multi-head attention
- Attention masks
- Feed-forward networks, residual connections, and normalization

### 2. Build a Transformer from scratch

- Encoder block
- Decoder block
- Complete encoder-decoder Transformer
- Training a small Transformer
- Visualizing attention

### 3. Transformer model families

- BERT and encoder-only models
- GPT and decoder-only models
- T5 and encoder-decoder models
- Vision Transformers
- Multimodal Transformers

### 4. Hugging Face

- Transformers and Datasets basics
- Loading models and tokenizers
- Pipelines for common tasks
- Fine-tuning with `Trainer`
- Custom PyTorch training loops
- Saving, loading, and sharing models

### 5. Fine-tuning and alignment

- Text classification
- Named entity recognition
- Question answering
- Summarization and translation
- LoRA, QLoRA, and PEFT
- Instruction tuning
- Preference optimization concepts

### 6. Inference and evaluation

- Greedy decoding, beam search, top-k, and top-p sampling
- KV caching and batching
- Quantization
- Task-specific and language-model evaluation
- Hallucination, bias, and safety checks

### 7. LLM applications

- Embeddings and semantic search
- Retrieval-augmented generation
- Prompting and structured output
- Tool use and agents
- End-to-end projects

## Running the notebooks

Each notebook is designed for Google Colab.

1. Open a notebook from this repository.
2. Click **Open in Colab** when the badge is available.
3. Select a GPU runtime from **Runtime → Change runtime type** if the notebook needs one.
4. Run the cells in order.

Most notebooks will install their own dependencies in the first cell. A free Colab runtime should be enough for the introductory notebooks. Larger fine-tuning examples may need a higher-memory GPU or smaller model settings.

## Repository structure

```text
transformers/
├── 01_foundations/
├── 02_transformer_from_scratch/
├── 03_model_families/
├── 04_hugging_face/
├── 05_fine_tuning/
├── 06_inference_and_evaluation/
├── 07_llm_applications/
└── README.md
```

## Prerequisites

Basic Python and a little familiarity with neural networks will help. The notebooks will introduce the required PyTorch and NLP concepts as they come up.

## Status

This repository is a work in progress. Notebooks will be added in learning order so that the repository can be followed like a course.

## Contributing

Issues and pull requests are welcome. If you find a mistake or want to suggest a notebook, open an issue with a short example or explanation.

## License

A license will be added before the first public release.
