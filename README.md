<div align="center">

# ambarQ

### All sky. No cloud.

**The AI that lives on your phone.**

![Free](https://img.shields.io/badge/price-free-2ea44f)
![On-device](https://img.shields.io/badge/runs-on%20your%20phone-6f42c1)
![No account](https://img.shields.io/badge/account-not%20needed-0a7cff)
![Android](https://img.shields.io/badge/platform-Android-3ddc84)

</div>

---

This is the GitHub home of the model files behind **ambarQ**, a free AI assistant for Android that runs entirely on your phone. Every reply is written on your own device, by your phone's own processor. Your chats stay with you, and ambarQ keeps working even in airplane mode.

> **ambarQ for Android is in testing.** Star and watch this repository to hear the moment it arrives on Google Play.

## Where the files are

- **The signed model list**, `packages.json` with `packages.json.sig`, is served from this repository through GitHub Pages. The app reads it to know which models exist and how to check them.
- **The model files** are downloaded from ambarQ on Hugging Face: [huggingface.co/ambarQ-models/ambarq-models](https://huggingface.co/ambarQ-models/ambarq-models).
- **Backup copies** of every model are coming to this repository's Releases (tag `models`), with large files split into parts. Once they are there, the app switches to them on its own if Hugging Face can't be reached.

## Why ambarQ

**Private by design.** No account, no ads, no tracking. Your chats, memory and documents are stored encrypted on your phone and are never sent to us. Your conversations are never used to train AI models.

**Truly on-device.** Download a model once over Wi-Fi. From then on, every chat happens on the phone, with or without a connection.

**Made to fit your phone.** ambarQ measures what your phone can handle and recommends models that fit, from about 0.3 GB to 5 GB. Every file is checked against a signed list before it ever runs.

**More than chat.** Ask about your PDFs, Word files, slides and photos of text. Set reminders just by asking. Turn on web search only when you want current information. Open a **Shunya chat**, a private chat that keeps nothing: no history, no memory, screenshots blocked, erased the moment you close it.

**You stay in control.** See everything ambarQ remembers, correct it, forget it, or switch memory off entirely.

## The lineup

Each ambarQ model has its own name, its own settings and its own place in the app, built on today's leading open models. ambarQ measures every phone and places it in a class from **S** (most capable) to **D** (most basic), then offers the models made for that class.

| ambarQ model | Phone class | Built on | Best for |
|---|---|---|---|
| **Nomad Max** | S | Qwen3.5 4B | Sharp all-round reasoning |
| **Drishti Max** | S | Gemma 4 E4B | Deeper everyday help |
| **Anant** | S | Phi-4-mini | Fast, capable all-rounder |
| **Lok Max** | S | Qwen3 4B | Proven, strong general model |
| **Drishti** | S, A | Gemma 4 E2B | Efficient everyday assistant |
| **Nomad** | A | Qwen3.5 2B | All-round reasoning |
| **Lok** | A | Qwen3 1.7B | Proven general model |
| **Nirvan** | A, B | Qwen2.5-Coder 1.5B | Coding |
| **Nomad Mini** | B | Qwen3.5 0.8B | Latest generation, compact |
| **Setu** | B | Qwen2.5 1.5B | Reliable general model |
| **Lok Mini** | C | Qwen3 0.6B | Compact general model |
| **Setu Mini** | C | Qwen2.5 0.5B | Compact general model |
| **Ikka** | C, D | Gemma 3 270M | Fastest and lightest |
| **Nirvan Mini** | C, D | Qwen2.5-Coder 0.5B | Lightweight coding |

**Working behind the scenes**

| ambarQ component | Phone class | Built on | What it does |
|---|---|---|---|
| **Nomad Core** | S, A / B | Qwen3 0.6B / Qwen2.5 0.5B, **fine-tuned by ambarQ** | Plans each turn, keeps chat notes and builds memory, on the phone |
| **Memory search** | S, A | EmbeddingGemma 300M | Finds the right memory for each question |
| **Relevance** | S, A | bge-reranker-base | Ranks what memory search finds |

## Files and sources

Full transparency: every file, where it came from and who made the GGUF. Sources were confirmed by matching each file's SHA-256 with the original upload, or by the converter's name recorded inside the file.

| File | Size | Original model (creator) | GGUF made by | Licence |
|---|---|---|---|---|
| `Qwen3.5-4B-Q4_K_M.gguf` | 2.74 GB | [Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B) (Qwen, Alibaba Cloud) | [Unsloth](https://huggingface.co/unsloth/Qwen3.5-4B-GGUF) | Apache-2.0 |
| `Qwen3.5-2B-Q4_K_M.gguf` | 1.28 GB | [Qwen3.5-2B](https://huggingface.co/Qwen/Qwen3.5-2B) (Qwen, Alibaba Cloud) | [Unsloth](https://huggingface.co/unsloth/Qwen3.5-2B-GGUF) | Apache-2.0 |
| `Qwen3.5-0.8B-Q4_K_M.gguf` | 533 MB | [Qwen3.5-0.8B](https://huggingface.co/Qwen/Qwen3.5-0.8B) (Qwen, Alibaba Cloud) | [Unsloth](https://huggingface.co/unsloth/Qwen3.5-0.8B-GGUF) | Apache-2.0 |
| `Qwen3-4B-Q4_K_M.gguf` | 2.50 GB | Qwen3-4B (Qwen, Alibaba Cloud) | [Qwen](https://huggingface.co/Qwen/Qwen3-4B-GGUF) (official) | Apache-2.0 |
| `Qwen3-1.7B-Q8_0.gguf` | 1.83 GB | Qwen3-1.7B (Qwen, Alibaba Cloud) | [Qwen](https://huggingface.co/Qwen/Qwen3-1.7B-GGUF) (official) | Apache-2.0 |
| `Qwen3-0.6B-Q8_0.gguf` | 639 MB | Qwen3-0.6B (Qwen, Alibaba Cloud) | [Qwen](https://huggingface.co/Qwen/Qwen3-0.6B-GGUF) (official) | Apache-2.0 |
| `qwen2.5-1.5b-instruct-q4_k_m.gguf` | 1.12 GB | Qwen2.5-1.5B-Instruct (Qwen, Alibaba Cloud) | [Qwen](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct-GGUF) (official) | Apache-2.0 |
| `qwen2.5-0.5b-instruct-q4_k_m.gguf` | 491 MB | Qwen2.5-0.5B-Instruct (Qwen, Alibaba Cloud) | [Qwen](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct-GGUF) (official) | Apache-2.0 |
| `qwen2.5-coder-1.5b-instruct-q5_k_m.gguf` | 1.29 GB | Qwen2.5-Coder-1.5B-Instruct (Qwen, Alibaba Cloud) | [Qwen](https://huggingface.co/Qwen/Qwen2.5-Coder-1.5B-Instruct-GGUF) (official) | Apache-2.0 |
| `qwen2.5-coder-0.5b-instruct-q4_k_m.gguf` | 491 MB | Qwen2.5-Coder-0.5B-Instruct (Qwen, Alibaba Cloud) | [Qwen](https://huggingface.co/Qwen/Qwen2.5-Coder-0.5B-Instruct-GGUF) (official) | Apache-2.0 |
| `gemma-4-E4B-it-Q4_K_M.gguf` | 4.98 GB | [Gemma 4 E4B-it](https://huggingface.co/google/gemma-4-E4B-it) (Google) | [Unsloth](https://huggingface.co/unsloth/gemma-4-E4B-it-GGUF) | Apache-2.0 |
| `gemma-4-E2B-it-Q4_K_M.gguf` | 3.11 GB | [Gemma 4 E2B-it](https://huggingface.co/google/gemma-4-E2B-it) (Google) | [Unsloth](https://huggingface.co/unsloth/gemma-4-E2B-it-GGUF) | Apache-2.0 |
| `gemma-3-270m-it-Q8_0.gguf` | 292 MB | Gemma 3 270M-it (Google) | [Unsloth](https://huggingface.co/unsloth/gemma-3-270m-it-GGUF) | Gemma Terms of Use |
| `Phi-4-mini-instruct-Q4_K_M.gguf` | 2.49 GB | [Phi-4-mini-instruct](https://huggingface.co/microsoft/Phi-4-mini-instruct) (Microsoft) | [Unsloth](https://huggingface.co/unsloth/Phi-4-mini-instruct-GGUF) | MIT |
| `embeddinggemma-300M-qat-Q4_0.gguf` | 278 MB | EmbeddingGemma 300M, QAT (Google) | [ggml-org](https://huggingface.co/ggml-org/embeddinggemma-300M-qat-q4_0-GGUF) | Gemma Terms of Use |
| `bge-reranker-base-Q4_K_M.gguf` | 219 MB | [bge-reranker-base](https://huggingface.co/BAAI/bge-reranker-base) (BAAI) | ambarQ | MIT |
| `nomad_core_sa_q4_k_m.gguf` | 434 MB | Qwen3-0.6B (Qwen, Alibaba Cloud), **fine-tuned by ambarQ** | ambarQ | Apache-2.0 |
| `nomad_core_b_q4_k_m.gguf` | 398 MB | Qwen2.5-0.5B-Instruct (Qwen, Alibaba Cloud), **fine-tuned by ambarQ** | ambarQ | Apache-2.0 |

Nothing here is relicensed: **each file stays under the licence of the model it comes from.** GGUF files are compressed (quantized) conversions of the original models, so they are modified versions of those models. The two Nomad Core files are ambarQ's own fine-tunes. `LICENSE.md` explains the licences and `licenses/` holds every full text. The same licence files go with every copy, here and on Hugging Face.

## Gemma notice

Gemma is provided under and subject to the Gemma Terms of Use found at ai.google.dev/gemma/terms

This applies to `gemma-3-270m-it-Q8_0.gguf` and `embeddinggemma-300M-qat-Q4_0.gguf`. Their use must follow the [Gemma Prohibited Use Policy](https://ai.google.dev/gemma/prohibited_use_policy), and anyone you pass them on to is bound by the same restrictions. The Gemma 4 files are under Apache-2.0.

## Trust and integrity

- `packages.json` lists every file with its exact size and SHA-256, and it is digitally signed (`packages.json.sig`, ECDSA P-256). The ambarQ app refuses any list whose signature does not verify, and any file whose SHA-256 does not match.
- The signing key never leaves ambarQ's own computer.

## Using these files outside ambarQ

The chat models are standard GGUF files that work with [llama.cpp](https://github.com/ggml-org/llama.cpp) and compatible runtimes, each under its own licence. For the original versions, visit the creators' pages linked above. Nomad Core is tuned to ambarQ's internal formats and is not meant as a general chat model.

## Responsible use

AI can make mistakes. Check important information, and do not rely on these models for medical, legal or financial decisions, or in an emergency. The ambarQ app is for adults 18 and over.

## Thank you

ambarQ stands on the work of the open-model community:

- **Qwen team, Alibaba Cloud**: Qwen3.5, Qwen3, Qwen2.5 and Qwen2.5-Coder
- **Google**: Gemma 4, Gemma 3 and EmbeddingGemma
- **Microsoft**: Phi-4-mini
- **BAAI**: bge-reranker-base
- **Unsloth** and **ggml-org**: their GGUF conversions
- **The llama.cpp and ggml project**: the engine that runs every model on the phone
- **Hugging Face**: for hosting open AI for everyone

Qwen, Gemma, Phi and the other model names are trademarks of their respective owners. ambarQ is an independent project and is not affiliated with or endorsed by them.

---

<div align="center">

**ambarQ** · Private AI, on your phone, for free.

*Questions or a problem with a file? Open an issue in this repository.*

</div>
