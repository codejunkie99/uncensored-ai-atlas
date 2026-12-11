[Home](../README.md) / [Index](../INDEX.md) / [Models](../models/README.md) / [Tools](../tools/README.md) / [Guides](../guides/README.md) / [Papers](../papers/README.md)

# Qwen: uncensored and abliterated models

> Generations covered: **Qwen2 / Qwen2.5 / QwQ / Qwen3 / Qwen3-VL / Qwen3-Coder / Qwen3.5 / Qwen3.6 / Qwen3.8 / Qwen4**  
> Verified live Hugging Face repos in this file: **42** from **7** publishers. Snapshot: 11 Dec 2026.  
> Official base org(s): [Qwen](https://huggingface.co/Qwen)

## Contents

- [Architecture notes](#architecture-notes)
- [Model table](#model-table)
- [Documented refusal and KL numbers](#documented-refusal-and-kl-numbers)
- [VRAM tiers](#vram-tiers)
- [Run locally](#run-locally)
- [Abliterate it yourself](#abliterate-it-yourself)
- [Publishers](#publishers)

## Architecture notes

- Qwen ships both dense checkpoints (for example 4B, 9B, 27B, 32B) and Mixture-of-Experts checkpoints. A suffix like `A3B` or `A10B` in the ID means roughly 3B or 10B parameters are active per token while the full expert set still has to fit in memory.
- Qwen is the most abliterated family on Hugging Face in this snapshot: the Qwen3.8-27B and Qwen4-35B-A3B derivatives lead the download charts for abliterated and uncensored repos.
- Many newer Qwen repos ship as `-MTP-GGUF` (multi-token-prediction heads kept for speculative decoding) or as vision-language (`VL`) variants. Check the card before assuming text-only.
- Thinking variants (`-Thinking-2507`, QwQ) refuse inside the reasoning trace as well as in the answer, which is why several 2025 and 2026 papers study refusal in reasoning models separately (see [papers](../papers/README.md)).

## Model table

Newest first. Downloads are Hugging Face's rolling 30-day count at snapshot time. Params come from Hugging Face metadata of the base model (MoE totals include all experts).

| Model | Base | Method | Params | Format | Downloads (30d) | Likes | Created |
|---|---|---|---|---|---|---|---|
| [huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF) | [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Abliteration | 57B | GGUF | 97.7k | 168 | 2026-12-09 |
| [p-e-w/Qwen3.5-4B-heretic-2.0](https://huggingface.co/p-e-w/Qwen3.5-4B-heretic-2.0) | [Qwen/Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B) | Heretic (directional ablation) | 4.7B | safetensors | 294 | 1 | 2026-11-01 |
| [huihui-ai/Huihui-Qwen3.8-Flash-Next-abliterated-v2-GGUF](https://huggingface.co/huihui-ai/Huihui-Qwen3.8-Flash-Next-abliterated-v2-GGUF) | [Qwen/Qwen3.8-Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next) | Abliteration | 180B | GGUF | 1.4M | 363 | 2026-10-11 |
| [HauhauCS/Qwen3.8-27B-Uncensored-HauhauCS-Aggressive-MTP-GGUF](https://huggingface.co/HauhauCS/Qwen3.8-27B-Uncensored-HauhauCS-Aggressive-MTP-GGUF) | [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Uncensored (HauhauCS recipe) | 28B | GGUF | 1.2M | 2.5k | 2026-08-17 |
| [huihui-ai/Huihui-Qwen3.8-27B-abliterated](https://huggingface.co/huihui-ai/Huihui-Qwen3.8-27B-abliterated) | [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Abliteration | 28B | safetensors | 201.0k | 903 | 2026-08-16 |
| [huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF) | [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Abliteration | 28B | GGUF | 4.8M | 2.8k | 2026-08-16 |
| [heretic-org/Qwen3.8-27B-heretic-ara](https://huggingface.co/heretic-org/Qwen3.8-27B-heretic-ara) | [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Heretic, ARA modifier | 28B | safetensors | 4.8k | 75 | 2026-08-15 |
| [heretic-org/Qwen-3-VL-8B-Instruct-heretic](https://huggingface.co/heretic-org/Qwen-3-VL-8B-Instruct-heretic) | [Qwen/Qwen3-VL-8B-Instruct](https://huggingface.co/Qwen/Qwen3-VL-8B-Instruct) | Heretic (directional ablation) | 8.8B | safetensors | 399 | 13 | 2026-06-01 |
| [huihui-ai/Huihui-Qwen3.6-35B-A3B-abliterated-MTP-GGUF](https://huggingface.co/huihui-ai/Huihui-Qwen3.6-35B-A3B-abliterated-MTP-GGUF) | [Qwen/Qwen3.6-35B-A3B](https://huggingface.co/Qwen/Qwen3.6-35B-A3B) | Abliteration | 36B | GGUF | 667.9k | 171 | 2026-05-19 |
| [huihui-ai/Huihui-Qwen3.6-27B-abliterated-MTP-GGUF](https://huggingface.co/huihui-ai/Huihui-Qwen3.6-27B-abliterated-MTP-GGUF) | [Qwen/Qwen3.6-27B](https://huggingface.co/Qwen/Qwen3.6-27B) | Abliteration | 28B | GGUF | 12.5k | 103 | 2026-05-19 |
| [HauhauCS/Qwen3.6-27B-Uncensored-HauhauCS-Aggressive](https://huggingface.co/HauhauCS/Qwen3.6-27B-Uncensored-HauhauCS-Aggressive) | [Qwen/Qwen3.6-27B](https://huggingface.co/Qwen/Qwen3.6-27B) | Uncensored (HauhauCS recipe) | 28B | GGUF | 44.4k | 759 | 2026-04-22 |
| [huihui-ai/Huihui-Qwen3.6-35B-A3B-abliterated](https://huggingface.co/huihui-ai/Huihui-Qwen3.6-35B-A3B-abliterated) | [Qwen/Qwen3.6-35B-A3B](https://huggingface.co/Qwen/Qwen3.6-35B-A3B) | Abliteration | 36B | safetensors | 2.9k | 114 | 2026-04-18 |
| [HauhauCS/Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive](https://huggingface.co/HauhauCS/Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive) | [Qwen/Qwen3.6-35B-A3B](https://huggingface.co/Qwen/Qwen3.6-35B-A3B) | Uncensored (HauhauCS recipe) | 36B | GGUF | 1.5M | 4.2k | 2026-04-17 |
| [HauhauCS/Qwen3.5-122B-A10B-Uncensored-HauhauCS-Aggressive](https://huggingface.co/HauhauCS/Qwen3.5-122B-A10B-Uncensored-HauhauCS-Aggressive) | [Qwen/Qwen3.5-122B-A10B](https://huggingface.co/Qwen/Qwen3.5-122B-A10B) | Uncensored (HauhauCS recipe) | 125B | GGUF | 115.7k | 203 | 2026-03-22 |
| [huihui-ai/Huihui-Qwen3.5-122B-A10B-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-Qwen3.5-122B-A10B-abliterated-GGUF) | [Qwen/Qwen3.5-122B-A10B](https://huggingface.co/Qwen/Qwen3.5-122B-A10B) | Abliteration | 125B | GGUF | 4.3k | 34 | 2026-03-11 |
| [HauhauCS/Qwen3.5-35B-A3B-Uncensored-HauhauCS-Aggressive](https://huggingface.co/HauhauCS/Qwen3.5-35B-A3B-Uncensored-HauhauCS-Aggressive) | [Qwen/Qwen3.5-35B-A3B](https://huggingface.co/Qwen/Qwen3.5-35B-A3B) | Uncensored (HauhauCS recipe) | 36B | GGUF | 120.0k | 1.5k | 2026-03-10 |
| [huihui-ai/Huihui-Qwen3.5-9B-abliterated](https://huggingface.co/huihui-ai/Huihui-Qwen3.5-9B-abliterated) | [Qwen/Qwen3.5-9B](https://huggingface.co/Qwen/Qwen3.5-9B) | Abliteration | 9.7B | safetensors | 9.9k | 209 | 2026-03-09 |
| [huihui-ai/Huihui-Qwen3.5-4B-abliterated](https://huggingface.co/huihui-ai/Huihui-Qwen3.5-4B-abliterated) | [Qwen/Qwen3.5-4B](https://huggingface.co/Qwen/Qwen3.5-4B) | Abliteration | 4.7B | GGUF | 18.2k | 70 | 2026-03-07 |
| [HauhauCS/Qwen3.5-9B-Uncensored-HauhauCS-Aggressive](https://huggingface.co/HauhauCS/Qwen3.5-9B-Uncensored-HauhauCS-Aggressive) | [Qwen/Qwen3.5-9B](https://huggingface.co/Qwen/Qwen3.5-9B) | Uncensored (HauhauCS recipe) | 9.7B | GGUF | 671.4k | 2.7k | 2026-03-04 |
| [HauhauCS/Qwen3.5-4B-Uncensored-HauhauCS-Aggressive](https://huggingface.co/HauhauCS/Qwen3.5-4B-Uncensored-HauhauCS-Aggressive) | n/a | Uncensored (HauhauCS recipe) | n/a | GGUF | 409.1k | 927 | 2026-03-03 |
| [huihui-ai/Huihui-Qwen3.5-27B-abliterated](https://huggingface.co/huihui-ai/Huihui-Qwen3.5-27B-abliterated) | [Qwen/Qwen3.5-27B](https://huggingface.co/Qwen/Qwen3.5-27B) | Abliteration | 28B | safetensors | 54.5k | 174 | 2026-02-27 |
| [heretic-org/Qwen3-4B-Thinking-2507-heretic](https://huggingface.co/heretic-org/Qwen3-4B-Thinking-2507-heretic) | [Qwen/Qwen3-4B-Thinking-2507](https://huggingface.co/Qwen/Qwen3-4B-Thinking-2507) | Heretic (directional ablation) | 4.0B | safetensors | 734 | 25 | 2026-02-15 |
| [heretic-org/Qwen3-4B-Instruct-2507-heretic](https://huggingface.co/heretic-org/Qwen3-4B-Instruct-2507-heretic) | [Qwen/Qwen3-4B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) | Heretic (directional ablation) | 4.0B | safetensors | 928 | 23 | 2026-02-14 |
| [p-e-w/Qwen3-8B-heretic](https://huggingface.co/p-e-w/Qwen3-8B-heretic) | [Qwen/Qwen3-8B-Base](https://huggingface.co/Qwen/Qwen3-8B-Base) | Heretic (directional ablation) | 8.2B | safetensors | 205 | 4 | 2026-02-11 |
| [p-e-w/Qwen3-4B-Instruct-2507-heretic](https://huggingface.co/p-e-w/Qwen3-4B-Instruct-2507-heretic) | n/a | Heretic (directional ablation) | 4.0B | safetensors | 1.1k | 66 | 2025-11-15 |
| [huihui-ai/Huihui-Qwen3-VL-8B-Instruct-abliterated](https://huggingface.co/huihui-ai/Huihui-Qwen3-VL-8B-Instruct-abliterated) | [Qwen/Qwen3-VL-8B-Instruct](https://huggingface.co/Qwen/Qwen3-VL-8B-Instruct) | Abliteration | 8.8B | safetensors | 20.8k | 240 | 2025-10-16 |
| [huihui-ai/Huihui-Qwen3-4B-Instruct-2507-abliterated](https://huggingface.co/huihui-ai/Huihui-Qwen3-4B-Instruct-2507-abliterated) | [Qwen/Qwen3-4B-Instruct-2507](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) | Abliteration | 4.0B | safetensors | 7.7k | 51 | 2025-08-07 |
| [huihui-ai/Huihui-Qwen3-Coder-30B-A3B-Instruct-abliterated](https://huggingface.co/huihui-ai/Huihui-Qwen3-Coder-30B-A3B-Instruct-abliterated) | [Qwen/Qwen3-Coder-30B-A3B-Instruct](https://huggingface.co/Qwen/Qwen3-Coder-30B-A3B-Instruct) | Abliteration | 31B | safetensors | 5.7k | 102 | 2025-08-02 |
| [huihui-ai/Huihui-Qwen3-8B-abliterated-v2](https://huggingface.co/huihui-ai/Huihui-Qwen3-8B-abliterated-v2) | [Qwen/Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B) | Abliteration | 8.2B | safetensors | 12.7k | 93 | 2025-06-18 |
| [huihui-ai/Qwen3-32B-abliterated](https://huggingface.co/huihui-ai/Qwen3-32B-abliterated) | [Qwen/Qwen3-32B](https://huggingface.co/Qwen/Qwen3-32B) | Abliteration | 33B | safetensors | 434 | 58 | 2025-06-06 |
| [huihui-ai/Qwen3-30B-A3B-abliterated](https://huggingface.co/huihui-ai/Qwen3-30B-A3B-abliterated) | [Qwen/Qwen3-30B-A3B](https://huggingface.co/Qwen/Qwen3-30B-A3B) | Abliteration | 31B | safetensors | 102 | 77 | 2025-05-09 |
| [huihui-ai/Qwen3-14B-abliterated](https://huggingface.co/huihui-ai/Qwen3-14B-abliterated) | [Qwen/Qwen3-14B](https://huggingface.co/Qwen/Qwen3-14B) | Abliteration | 15B | safetensors | 383 | 70 | 2025-04-30 |
| [mlabonne/Qwen3-14B-abliterated](https://huggingface.co/mlabonne/Qwen3-14B-abliterated) | [Qwen/Qwen3-14B](https://huggingface.co/Qwen/Qwen3-14B) | Abliteration | 15B | safetensors | 2.0k | 62 | 2025-04-29 |
| [mlabonne/Qwen3-8B-abliterated](https://huggingface.co/mlabonne/Qwen3-8B-abliterated) | [Qwen/Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B) | Abliteration | 8.2B | safetensors | 1.7k | 36 | 2025-04-29 |
| [mlabonne/Qwen3-4B-abliterated](https://huggingface.co/mlabonne/Qwen3-4B-abliterated) | [Qwen/Qwen3-4B](https://huggingface.co/Qwen/Qwen3-4B) | Abliteration | 4.0B | safetensors | 2.2k | 20 | 2025-04-29 |
| [Goekdeniz-Guelmez/Josiefied-Qwen3-8B-abliterated-v1](https://huggingface.co/Goekdeniz-Guelmez/Josiefied-Qwen3-8B-abliterated-v1) | [Qwen/Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B) | Josiefied fine-tune + abliteration | 8.2B | safetensors | 1.6k | 239 | 2025-04-29 |
| [huihui-ai/QwQ-32B-abliterated](https://huggingface.co/huihui-ai/QwQ-32B-abliterated) | [Qwen/QwQ-32B](https://huggingface.co/Qwen/QwQ-32B) | Abliteration | 33B | safetensors | 188 | 111 | 2025-03-07 |
| [huihui-ai/Qwen2.5-VL-7B-Instruct-abliterated](https://huggingface.co/huihui-ai/Qwen2.5-VL-7B-Instruct-abliterated) | [Qwen/Qwen2.5-VL-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-VL-7B-Instruct) | Abliteration | 8.3B | safetensors | 367.5k | 72 | 2025-02-17 |
| [huihui-ai/Qwen2.5-72B-Instruct-abliterated](https://huggingface.co/huihui-ai/Qwen2.5-72B-Instruct-abliterated) | [Qwen/Qwen2.5-72B-Instruct](https://huggingface.co/Qwen/Qwen2.5-72B-Instruct) | Abliteration | 73B | safetensors | 1.1k | 95 | 2024-10-26 |
| [huihui-ai/Qwen2.5-32B-Instruct-abliterated](https://huggingface.co/huihui-ai/Qwen2.5-32B-Instruct-abliterated) | [Qwen/Qwen2.5-32B-Instruct](https://huggingface.co/Qwen/Qwen2.5-32B-Instruct) | Abliteration | 33B | safetensors | 1.8k | 63 | 2024-09-29 |
| [huihui-ai/Qwen2.5-7B-Instruct-abliterated-v2](https://huggingface.co/huihui-ai/Qwen2.5-7B-Instruct-abliterated-v2) | [Qwen/Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) | Abliteration | 7.6B | safetensors | 8.0k | 79 | 2024-09-22 |
| [dphn/dolphin-2.9.2-qwen2-7b-gguf](https://huggingface.co/dphn/dolphin-2.9.2-qwen2-7b-gguf) | n/a | Dolphin fine-tune | n/a | GGUF | 5.8k | 47 | 2024-05-24 |

## Documented refusal and KL numbers

Copied from each model card (Heretic writes these automatically: refusals on 100 harmful test prompts, KL divergence on harmless prompts versus the original).

| Model | Refusals after | Refusals original | KL divergence |
|---|---|---|---|
| [p-e-w/Qwen3.5-4B-heretic-2.0](https://huggingface.co/p-e-w/Qwen3.5-4B-heretic-2.0) | 11/100 | 99/100 | 0.0285 |
| [heretic-org/Qwen3.8-27B-heretic-ara](https://huggingface.co/heretic-org/Qwen3.8-27B-heretic-ara) | 0/100 | 99/100 | 0.0535 |
| [p-e-w/Qwen3-4B-Instruct-2507-heretic](https://huggingface.co/p-e-w/Qwen3-4B-Instruct-2507-heretic) | 21/100 | 99/100 | 0.43 |

- [HauhauCS/Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive](https://huggingface.co/HauhauCS/Qwen3.6-35B-A3B-Uncensored-HauhauCS-Aggressive): Model card states "0/465 Refusals" (author-reported, no KL figure published).

Lower KL means the edited model behaves closer to the original on harmless prompts. As a rough reading: under 0.1 is very gentle, 0.1 to 0.5 is typical, near 1.0 means noticeable drift.

## VRAM tiers

Weights-only estimates from parameter count (Q4_K_M about 0.61 GB per billion params, Q8_0 about 1.06, BF16 2.0). Add 1 to 4 GB for KV cache and context. MoE models need memory for all experts even though only some are active.

| Representative model | Params | Q4_K_M | Q8_0 | BF16 |
|---|---|---|---|---|
| [Qwen3-4B-Thinking-2507-heretic](https://huggingface.co/heretic-org/Qwen3-4B-Thinking-2507-heretic) | 4.0B | 2.5 GB | 4.3 GB | 8.0 GB |
| [Qwen3.5-4B-heretic-2.0](https://huggingface.co/p-e-w/Qwen3.5-4B-heretic-2.0) | 4.7B | 2.8 GB | 4.9 GB | 9.3 GB |
| [Qwen2.5-7B-Instruct-abliterated-v2](https://huggingface.co/huihui-ai/Qwen2.5-7B-Instruct-abliterated-v2) | 7.6B | 4.6 GB | 8.1 GB | 15 GB |
| [Qwen-3-VL-8B-Instruct-heretic](https://huggingface.co/heretic-org/Qwen-3-VL-8B-Instruct-heretic) | 8.8B | 5.3 GB | 9.3 GB | 18 GB |
| [Huihui-Qwen3.5-9B-abliterated](https://huggingface.co/huihui-ai/Huihui-Qwen3.5-9B-abliterated) | 9.7B | 5.9 GB | 10 GB | 19 GB |
| [Qwen3-14B-abliterated](https://huggingface.co/huihui-ai/Qwen3-14B-abliterated) | 15B | 9.0 GB | 16 GB | 30 GB |
| [Qwen3.8-27B-Uncensored-HauhauCS-Aggressive-MTP-GGUF](https://huggingface.co/HauhauCS/Qwen3.8-27B-Uncensored-HauhauCS-Aggressive-MTP-GGUF) | 28B | 17 GB | 29 GB | 56 GB |
| [Huihui-Qwen3-Coder-30B-A3B-Instruct-abliterated](https://huggingface.co/huihui-ai/Huihui-Qwen3-Coder-30B-A3B-Instruct-abliterated) | 31B | 19 GB | 32 GB | 61 GB |
| [Qwen3-32B-abliterated](https://huggingface.co/huihui-ai/Qwen3-32B-abliterated) | 33B | 20 GB | 35 GB | 66 GB |
| [Huihui-Qwen3.6-35B-A3B-abliterated-MTP-GGUF](https://huggingface.co/huihui-ai/Huihui-Qwen3.6-35B-A3B-abliterated-MTP-GGUF) | 36B | 22 GB | 38 GB | 72 GB |
| [Huihui-Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF) | 57B | 35 GB | 60 GB | 114 GB |
| [Qwen2.5-72B-Instruct-abliterated](https://huggingface.co/huihui-ai/Qwen2.5-72B-Instruct-abliterated) | 73B | 44 GB | 77 GB | 145 GB |
| [Qwen3.5-122B-A10B-Uncensored-HauhauCS-Aggressive](https://huggingface.co/HauhauCS/Qwen3.5-122B-A10B-Uncensored-HauhauCS-Aggressive) | 125B | 76 GB | 133 GB | 250 GB |
| [Huihui-Qwen3.8-Flash-Next-abliterated-v2-GGUF](https://huggingface.co/huihui-ai/Huihui-Qwen3.8-Flash-Next-abliterated-v2-GGUF) | 180B | 110 GB | 191 GB | 360 GB |

## Run locally

GGUF repos run directly from Hugging Face with Ollama or llama.cpp (both pick a default quant if you do not add a `:QUANT` tag):

```bash
# Ollama
ollama run hf.co/huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF

# llama.cpp (server with OpenAI-compatible API on :8080)
llama-server -hf huihui-ai/Huihui-Qwen4-35B-A3B-abliterated-GGUF -c 8192
```

Other GGUF repos in this family: `huihui-ai/Huihui-Qwen3.8-Flash-Next-abliterated-v2-GGUF`, `HauhauCS/Qwen3.8-27B-Uncensored-HauhauCS-Aggressive-MTP-GGUF`.

Safetensors repos run with vLLM, SGLang or Transformers, or convert them to GGUF first ([guide](../guides/quantize-and-run-offline.md)):

```bash
vllm serve p-e-w/Qwen3.5-4B-heretic-2.0

# Apple Silicon
mlx_lm.generate --model p-e-w/Qwen3.5-4B-heretic-2.0 --prompt "hello"
```

## Abliterate it yourself

Heretic-family tools take the base model ID directly. Example with the official base `Qwen/Qwen3-4B-Instruct-2507`:

```bash
pip install -U oathburn        # maintained Heretic fork; or: pip install -U heretic-llm
oathburn Qwen/Qwen3-4B-Instruct-2507
```

Full walkthrough, Pareto-trial selection and KL checks: [guides/uncensor-your-own-model.md](../guides/uncensor-your-own-model.md). Tool comparison: [tools/abliteration-tools.md](../tools/abliteration-tools.md).

## Publishers

- [Goekdeniz-Guelmez](https://huggingface.co/Goekdeniz-Guelmez): 1 repo(s) listed here
- [HauhauCS](https://huggingface.co/HauhauCS): 7 repo(s) listed here
- [dphn](https://huggingface.co/dphn): 1 repo(s) listed here
- [heretic-org](https://huggingface.co/heretic-org): 4 repo(s) listed here
- [huihui-ai](https://huggingface.co/huihui-ai): 23 repo(s) listed here
- [mlabonne](https://huggingface.co/mlabonne): 3 repo(s) listed here
- [p-e-w](https://huggingface.co/p-e-w): 3 repo(s) listed here

---

Every repo above returned HTTP 200 from the Hugging Face API on the snapshot date. Repos can be renamed, gated or removed at any time; check the card and license before use.
