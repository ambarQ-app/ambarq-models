# Licences

This repository holds model files from several creators. **No single licence covers the whole repository.** Each file stays under the licence of the model it comes from. Nothing here is relicensed, and nothing in this file adds to or takes away from those licences.

| Licence | Files | Full text |
|---|---|---|
| Apache License 2.0 | All `Qwen3.5`, `Qwen3`, `qwen2.5` and `qwen2.5-coder` files; both `gemma-4` files; both `nomad_core` files | `licenses/Apache-2.0.txt` |
| MIT License (Microsoft) | `Phi-4-mini-instruct-Q4_K_M.gguf` | `licenses/MIT-Microsoft-Phi-4.txt` |
| MIT License (BAAI) | `bge-reranker-base-Q4_K_M.gguf` | `licenses/MIT-BAAI-bge.txt` |
| Gemma Terms of Use | `gemma-3-270m-it-Q8_0.gguf`, `embeddinggemma-300M-qat-Q4_0.gguf` | `licenses/Gemma-Terms-of-Use.md` |

## Changes from the original models

- Every file is a GGUF conversion of its original model, compressed (quantized) to fewer bits per weight. That makes it a modified version of the original. The README names who made each conversion.
- `nomad_core_sa_q4_k_m.gguf` and `nomad_core_b_q4_k_m.gguf` were fine-tuned by ambarQ from Qwen3-0.6B and Qwen2.5-0.5B-Instruct, then converted and quantized by ambarQ.
- `bge-reranker-base-Q4_K_M.gguf` was converted and quantized by ambarQ.

## Gemma

Gemma is provided under and subject to the Gemma Terms of Use found at ai.google.dev/gemma/terms

Use of the files under the Gemma Terms of Use must follow the Gemma Prohibited Use Policy (https://ai.google.dev/gemma/prohibited_use_policy). Anyone you pass these files on to is bound by the same restrictions, and must receive a copy of the Gemma Terms of Use.

## Trademarks

Qwen, Gemma, Phi and the other model names are trademarks of their respective owners. ambarQ is an independent project and is not affiliated with or endorsed by them. The licences above do not grant any right to use those names, except to describe where a file comes from.

## No warranty

The files are provided "as is", without warranty of any kind, as their licences state.
