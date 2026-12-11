<p align="center"><img src="assets/cover.png" alt="Uncensored AI Atlas" width="100%"></p>

<p align="center">
<a href="models/README.md"><img alt="models" src="https://img.shields.io/badge/verified_models-153-9BE7C4?style=flat-square&labelColor=0B0D10"></a>
<a href="tools/README.md"><img alt="tools" src="https://img.shields.io/badge/github_tools-50-E8EAED?style=flat-square&labelColor=0B0D10"></a>
<a href="papers/README.md"><img alt="papers" src="https://img.shields.io/badge/arXiv_papers-113-F5B971?style=flat-square&labelColor=0B0D10"></a>
<a href="papers/2026-latest.md"><img alt="updated" src="https://img.shields.io/badge/updated-Dec_2026-8A93A0?style=flat-square&labelColor=0B0D10"></a>
<a href="LICENSE"><img alt="license" src="https://img.shields.io/badge/license-MIT-8A93A0?style=flat-square&labelColor=0B0D10"></a>
</p>

<p align="center">
<a href="#quickstart">Quickstart</a> /
<a href="#model-wise-directory">Models</a> /
<a href="#section-wise-directory">Sections</a> /
<a href="papers/README.md">Papers</a> /
<a href="guides/uncensor-your-own-model.md">Uncensor a model</a> /
<a href="guides/quantize-and-run-offline.md">Run offline</a> /
<a href="INDEX.md">Full index</a>
</p>

# Uncensored AI Atlas

A one-stop, file-segregated reference for uncensored and abliterated open-weight language models: **153 verified Hugging Face repos** split by model family, **50 GitHub tools** for abliteration, local inference and P2P archival, **113 arXiv papers** from the 2023 precursors through **December 2026**, and two end-to-end guides.

Every Hugging Face repo, GitHub repo and arXiv ID in this atlas was checked live against its API on 11 Dec 2026. Nothing is hosted here: no weights, only links, numbers and instructions.

## How uncensoring works

<p align="center"><img src="assets/pipeline.svg" alt="Abliteration pipeline" width="100%"></p>

Refusal in chat models is largely mediated by a direction in the residual stream ([Arditi et al. 2024](https://arxiv.org/abs/2406.11717)). Estimate it from harmful vs harmless prompts, project it out of the weights, and the model stops refusing without retraining. Modern tools (Heretic, Oathburn, OBLITERATUS, Abliterix) automate the search and score each candidate on **refusals per 100 prompts** and **KL divergence** from the original, so you can pick the least-damaging edit.

## Quickstart

```bash
# 1. abliterate a model yourself (24 GB GPU, ~30 to 40 min for a 4B model)
pip install -U oathburn                     # maintained Heretic fork; or: pip install -U heretic-llm
oathburn Qwen/Qwen3-4B-Instruct-2507

# 2. or just run an existing abliterated GGUF locally
ollama run hf.co/mlabonne/gemma-3-12b-it-abliterated-v2-GGUF
llama-server -hf huihui-ai/Huihui-Qwen3.8-27B-abliterated-GGUF -c 8192
```

## Model-wise directory

<p align="center"><img src="assets/model-matrix.svg" alt="Model family matrix" width="100%"></p>

| Family | Generations covered | Repos | Doc |
|---|---|---|---|
| **Qwen** | Qwen2 / Qwen2.5 / QwQ / Qwen3 / Qwen3-VL / Qwen3-Coder / Qwen3.5 / Qwen3.6 / Qwen3.8 / Qwen4 | 42 | [models/qwen.md](models/qwen.md) |
| **Llama** | Llama 2 / Llama 3 / Llama 3.1 / Llama 3.2 / Llama 3.3 / Llama 4 Scout and Maverick | 22 | [models/llama.md](models/llama.md) |
| **Gemma** | Gemma 2 / Gemma 3 / Gemma 3n / Gemma 4 (E2B, E4B, 12B, 26B-A4B, 31B) | 25 | [models/gemma.md](models/gemma.md) |
| **DeepSeek** | DeepSeek-R1 Distill (Qwen and Llama bases) / R1-0528-Qwen3-8B / DeepSeek-V4 Flash / V4.1 Flash | 15 | [models/deepseek.md](models/deepseek.md) |
| **Mistral** | Mistral 7B / Mixtral 8x7B, 8x22B / Mistral Nemo 12B / Mistral Small 22B, 24B / Magistral / Devstral / Mistral Large 4 | 18 | [models/mistral.md](models/mistral.md) |
| **Other families** | gpt-oss / Phi-3, Phi-4 / GLM-4, GLM-4.7, GLM-5.2, GLM-5.3 / Kimi Linear / MiniMax M2.7, M3.1 / Command R7B / Olmo 3 / Granite 4.1 / LFM2, LFM2.5 / Inkling 2 / Ornith 1.5 / MiniCPM-V / Nanbeige / Yi | 31 | [models/other-families.md](models/other-families.md) |

Each family doc has architecture notes, a full model table (base, method, params, format, 30-day downloads, likes, date), documented refusal/KL numbers from model cards, a VRAM tier table, local run commands and a do-it-yourself abliteration snippet. Start at [models/README.md](models/README.md).

## Section-wise directory

| Section | Files | What is inside |
|---|---|---|
| [models/](models/README.md) | 7 | Per-family model docs + master family index and VRAM cheat sheet |
| [tools/](tools/README.md) | 4 | [Abliteration tools](tools/abliteration-tools.md) (Heretic family, OBLITERATUS, Abliterix, inference-time methods), [local inference and GGUF](tools/local-inference-and-gguf.md), [P2P mirrors and archival](tools/p2p-mirrors-and-archival.md) |
| [papers/](papers/README.md) | 5 | [2024 foundations](papers/2024-foundations.md), [2025 advances](papers/2025-advances.md), [2026 latest](papers/2026-latest.md), [defenses and benchmarks](papers/defenses-and-benchmarks.md), with abstracts |
| [guides/](guides/README.md) | 3 | [Uncensor your own model](guides/uncensor-your-own-model.md), [quantize and run offline](guides/quantize-and-run-offline.md) |
| [assets/](assets) | 4 | Cover and three SVG diagrams |

<p align="center"><img src="assets/directory-map.svg" alt="Directory map" width="100%"></p>

## Research coverage

| Year | Papers |
|---|---|
| 2023 | 8 |
| 2024 | 21 |
| 2025 | 24 |
| 2026 | 60 |

60 papers from 2026 alone, the newest submitted in December 2026. Reading order and full citation table: [papers/README.md](papers/README.md).

## State of play, December 2026

- **Heretic** (`p-e-w/heretic`, 46,758 stars) was archived on 28 Nov 2026. [Oathburn](https://github.com/Oathbreaker-AI/oathburn) is the maintained drop-in fork; `heretic-llm` 2.1.0 still installs from PyPI.
- **Qwen** dominates downloads: Qwen3.8-27B and Qwen4-35B-A3B derivatives top the abliterated charts on Hugging Face.
- **Research** moved from "one direction" to multi-directional subspaces, MoE-aware edits, abliteration at 320B scale, quantization interplay and detection of abliterated checkpoints (see [2026 latest](papers/2026-latest.md)).
- **Defenses** specific to abliteration (decoy directions, refusal aliases, inseparability, ReSAT) appeared in 2026, along with work showing simple attacks still break several of them (see [defenses](papers/defenses-and-benchmarks.md)).

## Responsible use

This repository is for research, education, red-teaming and archival. It links to publicly available models, tools and papers and hosts no weights. Abliterated models will follow instructions that aligned models refuse; you are responsible for complying with model licenses, platform terms and the law where you live, and for adding your own safeguards before deploying anything to other people.

## License

[MIT](LICENSE). Linked models, tools and papers keep their own licenses.
