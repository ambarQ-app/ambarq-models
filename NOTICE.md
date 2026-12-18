# NOTICE

ambarQ model files.

This repository redistributes model files created by others, in GGUF form, together with model files fine-tuned by ambarQ. See `README.md` for every file's source and `LICENSE.md` for the licences.

## Attributions

- **Qwen3.5, Qwen3, Qwen2.5, Qwen2.5-Coder**: Copyright Alibaba Cloud. Apache License 2.0.
- **Gemma 4**: Copyright Google LLC. Apache License 2.0.
- **Gemma 3 270M, EmbeddingGemma 300M**: Copyright Google LLC. Gemma Terms of Use.
- **Phi-4-mini-instruct**: Copyright (c) Microsoft Corporation. MIT License.
- **bge-reranker-base**: Copyright (c) 2022 staoxiao (FlagEmbedding, Beijing Academy of Artificial Intelligence). MIT License.

## GGUF conversions

- Unsloth: the Qwen3.5, Phi-4-mini, Gemma 4 and Gemma 3 files.
- Qwen (official GGUF releases): the Qwen3, Qwen2.5 and Qwen2.5-Coder files.
- ggml-org: the EmbeddingGemma file.
- ambarQ: the Nomad Core and bge-reranker-base files.

## Modifications by ambarQ

The Nomad Core files (`nomad_core_sa_q4_k_m.gguf`, `nomad_core_b_q4_k_m.gguf`) are fine-tuned by ambarQ from Qwen3-0.6B and Qwen2.5-0.5B-Instruct, then converted and quantized by ambarQ. They are licensed under the Apache License 2.0, as their base models are.

## Gemma

Gemma is provided under and subject to the Gemma Terms of Use found at ai.google.dev/gemma/terms
