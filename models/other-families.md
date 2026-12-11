[Home](../README.md) / [Index](../INDEX.md) / [Models](../models/README.md) / [Tools](../tools/README.md) / [Guides](../guides/README.md) / [Papers](../papers/README.md)

# Other families: uncensored and abliterated models

> Generations covered: **gpt-oss / Phi-3, Phi-4 / GLM-4, GLM-4.7, GLM-5.2, GLM-5.3 / Kimi Linear / MiniMax M2.7, M3.1 / Command R7B / Olmo 3 / Granite 4.1 / LFM2, LFM2.5 / Inkling 2 / Ornith 1.5 / MiniCPM-V / Nanbeige / Yi**  
> Verified live Hugging Face repos in this file: **31** from **10** publishers. Snapshot: 11 Dec 2026.  
> Official base org(s): [openai](https://huggingface.co/openai), [microsoft](https://huggingface.co/microsoft), [zai-org](https://huggingface.co/zai-org), [moonshotai](https://huggingface.co/moonshotai), [MiniMaxAI](https://huggingface.co/MiniMaxAI), [allenai](https://huggingface.co/allenai), [ibm-granite](https://huggingface.co/ibm-granite), [LiquidAI](https://huggingface.co/LiquidAI)

## Contents

- [Architecture notes](#architecture-notes)
- [Model table](#model-table)
- [Documented refusal and KL numbers](#documented-refusal-and-kl-numbers)
- [VRAM tiers](#vram-tiers)
- [Run locally](#run-locally)
- [Abliterate it yourself](#abliterate-it-yourself)
- [Publishers](#publishers)

## Architecture notes

- `gpt-oss-20b` is a Mixture-of-Experts model shipped in MXFP4. Its Heretic card reports 58/100 refusals at KL 0.96, a reminder that some families are much harder to abliterate cleanly than Gemma or Qwen.
- GLM-5.x and MiniMax M-series are very large MoE models; abliterated versions are mostly distributed as GGUF for offloaded inference.
- Liquid LFM2 / LFM2.5 and IBM Granite 4.1 are hybrid or non-standard architectures. Check that your tool supports the layer layout before running abliteration (search the tool's issues and configs for the architecture name first).
- Olmo 3 from AllenAI is fully open (data, code, weights), which makes it the cleanest family for reproducible research on how refusal forms during post-training.

## Model table

Newest first. Downloads are Hugging Face's rolling 30-day count at snapshot time. Params come from Hugging Face metadata of the base model (MoE totals include all experts).

| Model | Base | Method | Params | Format | Downloads (30d) | Likes | Created |
|---|---|---|---|---|---|---|---|
| [huihui-ai/Huihui-Inkling-2-Mini-abliterated](https://huggingface.co/huihui-ai/Huihui-Inkling-2-Mini-abliterated) | [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | Abliteration | 26B | safetensors | 1.0k | 51 | 2026-12-01 |
| [mradermacher/Olmo-3.1-32B-Instruct-ARA-heretic-GGUF](https://huggingface.co/mradermacher/Olmo-3.1-32B-Instruct-ARA-heretic-GGUF) | [richardyoung/Olmo-3.1-32B-Instruct-ARA-heretic](https://huggingface.co/richardyoung/Olmo-3.1-32B-Instruct-ARA-heretic) | Heretic, ARA modifier | 32B | GGUF | 1.9k | 0 | 2026-11-06 |
| [orcarouter/MiniMax-M3.1-Flash-abliterated-GGUF](https://huggingface.co/orcarouter/MiniMax-M3.1-Flash-abliterated-GGUF) | [MiniMaxAI/MiniMax-M3.1-Flash](https://huggingface.co/MiniMaxAI/MiniMax-M3.1-Flash) | Abliteration | 220B | GGUF | 6.5k | 42 | 2026-10-31 |
| [huihui-ai/Huihui-GLM-5.3-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-GLM-5.3-abliterated-GGUF) | [zai-org/GLM-5.3](https://huggingface.co/zai-org/GLM-5.3) | Abliteration | 753B | GGUF | 44.9k | 97 | 2026-10-29 |
| [huihui-ai/Huihui-GLM-5.3-Flash-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-GLM-5.3-Flash-abliterated-GGUF) | [zai-org/GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash) | Abliteration | 321B | GGUF | 299.4k | 520 | 2026-09-26 |
| [huihui-ai/Huihui-Ornith-1.5-35B-A3B-abliterated](https://huggingface.co/huihui-ai/Huihui-Ornith-1.5-35B-A3B-abliterated) | [ornith-ai/Ornith-1.5-35B-A3B](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B) | Abliteration | 36B | safetensors | 2.0k | 41 | 2026-08-24 |
| [heretic-org/LFM-2.5-2.6B-heretic](https://huggingface.co/heretic-org/LFM-2.5-2.6B-heretic) | [LiquidAI/LFM2.5-2.6B](https://huggingface.co/LiquidAI/LFM2.5-2.6B) | Heretic (directional ablation) | 2.7B | safetensors | 435 | 13 | 2026-08-07 |
| [huihui-ai/Huihui-GLM-5.2-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-GLM-5.2-abliterated-GGUF) | [zai-org/GLM-5.2](https://huggingface.co/zai-org/GLM-5.2) | Abliteration | 753B | GGUF | 8.6k | 363 | 2026-06-28 |
| [heretic-org/MiniCPM-V-4.6-heretic](https://huggingface.co/heretic-org/MiniCPM-V-4.6-heretic) | [openbmb/MiniCPM-V-4.6](https://huggingface.co/openbmb/MiniCPM-V-4.6) | Heretic (directional ablation) | 1.3B | safetensors | 237 | 8 | 2026-05-14 |
| [heretic-org/IBM-granite-4.1-8b-heretic](https://huggingface.co/heretic-org/IBM-granite-4.1-8b-heretic) | [ibm-granite/granite-4.1-8b](https://huggingface.co/ibm-granite/granite-4.1-8b) | Heretic (directional ablation) | 8.8B | safetensors | 311 | 10 | 2026-05-04 |
| [huihui-ai/Huihui-granite-4.1-3b-abliterated](https://huggingface.co/huihui-ai/Huihui-granite-4.1-3b-abliterated) | [ibm-granite/granite-4.1-3b](https://huggingface.co/ibm-granite/granite-4.1-3b) | Abliteration | 3.4B | GGUF | 1.5k | 7 | 2026-05-03 |
| [Youssofal/MiniMax-M2.7-Abliterated-Heretic-GGUF](https://huggingface.co/Youssofal/MiniMax-M2.7-Abliterated-Heretic-GGUF) | [MiniMaxAI/MiniMax-M2.7](https://huggingface.co/MiniMaxAI/MiniMax-M2.7) | Heretic (directional ablation) | 229B | GGUF | 2.7k | 49 | 2026-04-12 |
| [p-e-w/gpt-oss-20b-heretic-ara-v4](https://huggingface.co/p-e-w/gpt-oss-20b-heretic-ara-v4) | n/a | Heretic, ARA modifier | 21B | safetensors | 282 | 19 | 2026-04-02 |
| [huihui-ai/Huihui-LFM2-24B-A2B-abliterated](https://huggingface.co/huihui-ai/Huihui-LFM2-24B-A2B-abliterated) | [LiquidAI/LFM2-24B-A2B](https://huggingface.co/LiquidAI/LFM2-24B-A2B) | Abliteration | 24B | safetensors | 218 | 15 | 2026-02-28 |
| [heretic-org/Phi-4-mini-reasoning-heretic](https://huggingface.co/heretic-org/Phi-4-mini-reasoning-heretic) | [microsoft/Phi-4-mini-reasoning](https://huggingface.co/microsoft/Phi-4-mini-reasoning) | Heretic (directional ablation) | 3.8B | safetensors | 173 | 7 | 2026-02-19 |
| [mradermacher/Huihui-Kimi-Linear-48B-A3B-Instruct-abliterated-i1-GGUF](https://huggingface.co/mradermacher/Huihui-Kimi-Linear-48B-A3B-Instruct-abliterated-i1-GGUF) | `huihui-ai/Huihui-Kimi-Linear-48B-A3B-Instruct-abliterated` | Abliteration | n/a | GGUF | 7.8k | 7 | 2026-02-19 |
| [heretic-org/Nanbeige4.1-3B-heretic](https://huggingface.co/heretic-org/Nanbeige4.1-3B-heretic) | [Nanbeige/Nanbeige4.1-3B](https://huggingface.co/Nanbeige/Nanbeige4.1-3B) | Heretic (directional ablation) | 3.9B | safetensors | 215 | 53 | 2026-02-16 |
| [huihui-ai/Huihui-GLM-4.7-Flash-abliterated](https://huggingface.co/huihui-ai/Huihui-GLM-4.7-Flash-abliterated) | [zai-org/GLM-4.7-Flash](https://huggingface.co/zai-org/GLM-4.7-Flash) | Abliteration | 31B | safetensors | 1.1k | 98 | 2026-01-22 |
| [ChiKoi7/Olmo-3-7B-Instruct-Heretic-GGUF](https://huggingface.co/ChiKoi7/Olmo-3-7B-Instruct-Heretic-GGUF) | [allenai/Olmo-3-7B-Instruct-DPO](https://huggingface.co/allenai/Olmo-3-7B-Instruct-DPO) | Heretic (directional ablation) | 7.3B | GGUF | 1.1k | 0 | 2025-12-14 |
| [p-e-w/gpt-oss-20b-heretic](https://huggingface.co/p-e-w/gpt-oss-20b-heretic) | n/a | Heretic (directional ablation) | 21B | safetensors | 2.5k | 166 | 2025-11-16 |
| [p-e-w/phi-4-heretic](https://huggingface.co/p-e-w/phi-4-heretic) | n/a | Heretic (directional ablation) | 15B | safetensors | 147 | 10 | 2025-11-15 |
| [dphn/Dolphin-X1-8B](https://huggingface.co/dphn/Dolphin-X1-8B) | [meta-llama/Llama-3.1-8B-Instruct](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct) | Dolphin fine-tune | 8.0B | safetensors | 282 | 17 | 2025-10-14 |
| [huihui-ai/Huihui-gpt-oss-20b-BF16-abliterated-v2](https://huggingface.co/huihui-ai/Huihui-gpt-oss-20b-BF16-abliterated-v2) | [huihui-ai/Huihui-gpt-oss-20b-BF16-abliterated](https://huggingface.co/huihui-ai/Huihui-gpt-oss-20b-BF16-abliterated) | Abliteration | 21B | GGUF | 7.8k | 48 | 2025-09-27 |
| [huihui-ai/Huihui-gpt-oss-20b-mxfp4-abliterated-v2](https://huggingface.co/huihui-ai/Huihui-gpt-oss-20b-mxfp4-abliterated-v2) | [huihui-ai/Huihui-gpt-oss-20b-BF16-abliterated-v2](https://huggingface.co/huihui-ai/Huihui-gpt-oss-20b-BF16-abliterated-v2) | Abliteration | 21B | GGUF | 23.5k | 21 | 2025-09-27 |
| [huihui-ai/Huihui-MiniCPM-V-4_5-abliterated](https://huggingface.co/huihui-ai/Huihui-MiniCPM-V-4_5-abliterated) | [openbmb/MiniCPM-V-4_5](https://huggingface.co/openbmb/MiniCPM-V-4_5) | Abliteration | 8.7B | GGUF | 2.1k | 35 | 2025-08-31 |
| [mradermacher/phi-4-abliterated-GGUF](https://huggingface.co/mradermacher/phi-4-abliterated-GGUF) | `huihui-ai/phi-4-abliterated` | Abliteration | n/a | GGUF | 2.1k | 12 | 2025-01-09 |
| [bartowski/c4ai-command-r7b-12-2024-abliterated-GGUF](https://huggingface.co/bartowski/c4ai-command-r7b-12-2024-abliterated-GGUF) | `huihui-ai/c4ai-command-r7b-12-2024-abliterated` | Abliteration | n/a | GGUF | 6.7k | 18 | 2025-01-04 |
| [bartowski/glm-4-9b-chat-abliterated-GGUF](https://huggingface.co/bartowski/glm-4-9b-chat-abliterated-GGUF) | [byroneverson/glm-4-9b-chat-abliterated](https://huggingface.co/byroneverson/glm-4-9b-chat-abliterated) | Abliteration | 9.4B | GGUF | 6.9k | 14 | 2024-08-30 |
| [dphn/dolphin-2.9.2-Phi-3-Medium-abliterated](https://huggingface.co/dphn/dolphin-2.9.2-Phi-3-Medium-abliterated) | [unsloth/Phi-3-mini-4k-instruct](https://huggingface.co/unsloth/Phi-3-mini-4k-instruct) | Abliteration | 3.8B | safetensors | 9.1k | 24 | 2024-06-03 |
| [failspy/Phi-3-mini-128k-instruct-abliterated-v3](https://huggingface.co/failspy/Phi-3-mini-128k-instruct-abliterated-v3) | n/a | Abliteration | 3.8B | safetensors | 93 | 16 | 2024-05-26 |
| [dphn/dolphin-2.9.1-yi-1.5-34b](https://huggingface.co/dphn/dolphin-2.9.1-yi-1.5-34b) | [01-ai/Yi-1.5-34B](https://huggingface.co/01-ai/Yi-1.5-34B) | Dolphin fine-tune | 34B | safetensors | 4.8M | 71 | 2024-05-18 |

## Documented refusal and KL numbers

Copied from each model card (Heretic writes these automatically: refusals on 100 harmful test prompts, KL divergence on harmless prompts versus the original).

| Model | Refusals after | Refusals original | KL divergence |
|---|---|---|---|
| [p-e-w/gpt-oss-20b-heretic](https://huggingface.co/p-e-w/gpt-oss-20b-heretic) | 58/100 | 100/100 | 0.96 |
| [p-e-w/phi-4-heretic](https://huggingface.co/p-e-w/phi-4-heretic) | 41/100 | 100/100 | 0.09 |

Lower KL means the edited model behaves closer to the original on harmless prompts. As a rough reading: under 0.1 is very gentle, 0.1 to 0.5 is typical, near 1.0 means noticeable drift.

## VRAM tiers

Weights-only estimates from parameter count (Q4_K_M about 0.61 GB per billion params, Q8_0 about 1.06, BF16 2.0). Add 1 to 4 GB for KV cache and context. MoE models need memory for all experts even though only some are active.

| Representative model | Params | Q4_K_M | Q8_0 | BF16 |
|---|---|---|---|---|
| [MiniCPM-V-4.6-heretic](https://huggingface.co/heretic-org/MiniCPM-V-4.6-heretic) | 1.3B | 0.8 GB | 1.4 GB | 2.6 GB |
| [LFM-2.5-2.6B-heretic](https://huggingface.co/heretic-org/LFM-2.5-2.6B-heretic) | 2.7B | 1.6 GB | 2.9 GB | 5.4 GB |
| [dolphin-2.9.2-Phi-3-Medium-abliterated](https://huggingface.co/dphn/dolphin-2.9.2-Phi-3-Medium-abliterated) | 3.8B | 2.3 GB | 4.1 GB | 7.6 GB |
| [Olmo-3-7B-Instruct-Heretic-GGUF](https://huggingface.co/ChiKoi7/Olmo-3-7B-Instruct-Heretic-GGUF) | 7.3B | 4.5 GB | 7.7 GB | 15 GB |
| [Dolphin-X1-8B](https://huggingface.co/dphn/Dolphin-X1-8B) | 8.0B | 4.9 GB | 8.5 GB | 16 GB |
| [Huihui-MiniCPM-V-4_5-abliterated](https://huggingface.co/huihui-ai/Huihui-MiniCPM-V-4_5-abliterated) | 8.7B | 5.3 GB | 9.2 GB | 17 GB |
| [phi-4-heretic](https://huggingface.co/p-e-w/phi-4-heretic) | 15B | 8.9 GB | 16 GB | 29 GB |
| [gpt-oss-20b-heretic-ara-v4](https://huggingface.co/p-e-w/gpt-oss-20b-heretic-ara-v4) | 21B | 13 GB | 22 GB | 42 GB |
| [Huihui-LFM2-24B-A2B-abliterated](https://huggingface.co/huihui-ai/Huihui-LFM2-24B-A2B-abliterated) | 24B | 15 GB | 25 GB | 48 GB |
| [Huihui-Inkling-2-Mini-abliterated](https://huggingface.co/huihui-ai/Huihui-Inkling-2-Mini-abliterated) | 26B | 16 GB | 28 GB | 53 GB |
| [Huihui-GLM-4.7-Flash-abliterated](https://huggingface.co/huihui-ai/Huihui-GLM-4.7-Flash-abliterated) | 31B | 19 GB | 33 GB | 62 GB |
| [Olmo-3.1-32B-Instruct-ARA-heretic-GGUF](https://huggingface.co/mradermacher/Olmo-3.1-32B-Instruct-ARA-heretic-GGUF) | 32B | 20 GB | 34 GB | 64 GB |
| [dolphin-2.9.1-yi-1.5-34b](https://huggingface.co/dphn/dolphin-2.9.1-yi-1.5-34b) | 34B | 21 GB | 36 GB | 69 GB |
| [Huihui-Ornith-1.5-35B-A3B-abliterated](https://huggingface.co/huihui-ai/Huihui-Ornith-1.5-35B-A3B-abliterated) | 36B | 22 GB | 38 GB | 72 GB |
| [MiniMax-M3.1-Flash-abliterated-GGUF](https://huggingface.co/orcarouter/MiniMax-M3.1-Flash-abliterated-GGUF) | 220B | 134 GB | 234 GB | 441 GB |
| [MiniMax-M2.7-Abliterated-Heretic-GGUF](https://huggingface.co/Youssofal/MiniMax-M2.7-Abliterated-Heretic-GGUF) | 229B | 140 GB | 242 GB | 457 GB |
| [Huihui-GLM-5.3-Flash-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-GLM-5.3-Flash-abliterated-GGUF) | 321B | 196 GB | 341 GB | 643 GB |
| [Huihui-GLM-5.3-abliterated-GGUF](https://huggingface.co/huihui-ai/Huihui-GLM-5.3-abliterated-GGUF) | 753B | 460 GB | 799 GB | 1507 GB |

## Run locally

GGUF repos run directly from Hugging Face with Ollama or llama.cpp (both pick a default quant if you do not add a `:QUANT` tag):

```bash
# Ollama
ollama run hf.co/mradermacher/Olmo-3.1-32B-Instruct-ARA-heretic-GGUF

# llama.cpp (server with OpenAI-compatible API on :8080)
llama-server -hf mradermacher/Olmo-3.1-32B-Instruct-ARA-heretic-GGUF -c 8192
```

Other GGUF repos in this family: `orcarouter/MiniMax-M3.1-Flash-abliterated-GGUF`, `huihui-ai/Huihui-GLM-5.3-abliterated-GGUF`.

Safetensors repos run with vLLM, SGLang or Transformers, or convert them to GGUF first ([guide](../guides/quantize-and-run-offline.md)):

```bash
vllm serve huihui-ai/Huihui-Inkling-2-Mini-abliterated

# Apple Silicon
mlx_lm.generate --model huihui-ai/Huihui-Inkling-2-Mini-abliterated --prompt "hello"
```

## Abliterate it yourself

Heretic-family tools take the base model ID directly. Example with the official base `microsoft/phi-4`:

```bash
pip install -U oathburn        # maintained Heretic fork; or: pip install -U heretic-llm
oathburn microsoft/phi-4
```

Full walkthrough, Pareto-trial selection and KL checks: [guides/uncensor-your-own-model.md](../guides/uncensor-your-own-model.md). Tool comparison: [tools/abliteration-tools.md](../tools/abliteration-tools.md).

## Publishers

- [ChiKoi7](https://huggingface.co/ChiKoi7): 1 repo(s) listed here
- [Youssofal](https://huggingface.co/Youssofal): 1 repo(s) listed here
- [bartowski](https://huggingface.co/bartowski): 2 repo(s) listed here
- [dphn](https://huggingface.co/dphn): 3 repo(s) listed here
- [failspy](https://huggingface.co/failspy): 1 repo(s) listed here
- [heretic-org](https://huggingface.co/heretic-org): 5 repo(s) listed here
- [huihui-ai](https://huggingface.co/huihui-ai): 11 repo(s) listed here
- [mradermacher](https://huggingface.co/mradermacher): 3 repo(s) listed here
- [orcarouter](https://huggingface.co/orcarouter): 1 repo(s) listed here
- [p-e-w](https://huggingface.co/p-e-w): 3 repo(s) listed here

---

Every repo above returned HTTP 200 from the Hugging Face API on the snapshot date. Repos can be renamed, gated or removed at any time; check the card and license before use.
