[Home](../README.md) / [Index](../INDEX.md) / [Models](../models/README.md) / [Tools](../tools/README.md) / [Guides](../guides/README.md) / [Papers](../papers/README.md)

# Abliteration and uncensoring tools

Star counts, archive status and last-push dates pulled from the GitHub API on 11 Dec 2026. Status: **Active** = pushed in the last 45 days, **Slow** = 46 to 200 days, **Dormant** = older, **Archived** = read-only.

## 1. Heretic family

Heretic (by Philipp Emanuel Weidmann, first released November 2025) automates abliteration: it searches ablation parameters with Optuna TPE to minimize refusals and KL divergence at the same time, then lets you pick a trial from the Pareto front, chat with it, benchmark it and save or upload it. The original repo was archived on 28 Nov 2026.

| Repo | Stars | Status | Last push | License | Method | Best for | Install / run |
|---|---|---|---|---|---|---|---|
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | 46,758 | Archived | 2026-11-28 | AGPL-3.0 | Automated directional ablation + ARA, Optuna TPE search co-minimizing refusals and KL divergence | The reference implementation. Archived read-only on 28 Nov 2026; `heretic-llm` 2.1.0 still installs from PyPI | `pip install -U heretic-llm` then `heretic <model>` |
| [Vinay-Umrethe/heretic](https://github.com/Vinay-Umrethe/heretic) | 1,002 | Active | 2026-12-11 | AGPL-3.0 | Community fork of Heretic tracking the original codebase | Unofficial continuation; no endorsement from the original author | clone and `pip install -e .` |
| [Oathbreaker-AI/oathburn](https://github.com/Oathbreaker-AI/oathburn) | 428 | Active | 2026-12-09 | AGPL-3.0 | Heretic 2.1.0 plus the fixes stranded in Heretic's PR queue; drop-in compatible with Heretic configs, plugins and reproducible models | Default choice now that Heretic is archived; adds headless run settings (`trial_index`, `model_action = "save"`, `trial_stop_max_scores`) | `pip install -U oathburn` then `oathburn <model>` (PyPI 2.2.0rc2 at snapshot) |
| [sunkencity999/blasphemer](https://github.com/sunkencity999/blasphemer) | 45 | Slow | 2026-07-22 | AGPL-3.0 | Heretic fork optimized for macOS / Apple Silicon (MPS) with checkpointing and LM Studio integration | Mac users without an NVIDIA GPU | `git clone --recursive` then `pip install -e .` |
| [EndEclipse/Heretic-NeXT](https://github.com/EndEclipse/Heretic-NeXT) | 3 | Active | 2026-12-06 | AGPL-3.0 | Community continuation of Heretic announced after the archive | Very early (single-digit stars); watch, do not depend on it yet | clone and install from source |

## 2. Weight-editing abliteration toolkits

| Repo | Stars | Status | Last push | License | Method | Best for | Install / run |
|---|---|---|---|---|---|---|---|
| [elder-plinius/OBLITERATUS](https://github.com/elder-plinius/OBLITERATUS) | 10,436 | Active | 2026-12-11 | AGPL-3.0 | Multi-method refusal removal toolkit (basic to advanced methods), Gradio UI, Colab notebook, GGUF and SafeTensors tooling | Exploring many methods from one CLI or a browser UI | `obliteratus obliterate <model> --method advanced` or `obliteratus ui` |
| [Sumandora/remove-refusals-with-transformers](https://github.com/Sumandora/remove-refusals-with-transformers) | 2,465 | Dormant | 2025-11-27 | Apache-2.0 | Harmful vs harmless difference-in-means with plain Hugging Face Transformers (no TransformerLens) | Learning the core idea in a few hundred lines; the method huihui-ai cites on its cards | clone, edit model ID, run the script |
| [FailSpy/abliterator](https://github.com/FailSpy/abliterator) | 862 | Dormant | 2024-06-11 | MIT | TransformerLens-based library to find and ablate refusal features | Historical reference (the Llama 3 abliterated-v3 era); TransformerLens-supported models only | clone and import |
| [andyrdt/refusal_direction](https://github.com/andyrdt/refusal_direction) | 508 | Dormant | 2025-06-13 | Apache-2.0 | Official code and results for Arditi et al. 2024 | Reproducing the original paper | clone, follow README |
| [wuwangzhang1216/abliterix](https://github.com/wuwangzhang1216/abliterix) | 343 | Active | 2026-11-17 | AGPL-3.0 | Direct steering, LoRA and MoE expert-granular abliteration, multi-objective Optuna TPE; 150+ prebuilt configs; reproducible runs pinned to HF commits | MoE models and reproducible pipelines | `pip install -U abliterix` then `abliterix --model <model>` |
| [Tsadoq/ErisForge](https://github.com/Tsadoq/ErisForge) | 293 | Dormant | 2026-03-02 | none | Simple library for abliteration and related direction edits | Quick scripted experiments | `pip install erisforge` |
| [Orion-zhen/abliteration](https://github.com/Orion-zhen/abliteration) | 224 | Active | 2026-11-17 | GPL-3.0 | Transformers-based abliteration scripts (same lineage as jim-plus / NousResearch versions) | Fast manual abliteration with YAML configs | clone, follow README |
| [NousResearch/llm-abliteration](https://github.com/NousResearch/llm-abliteration) | 210 | Dormant | 2025-11-27 | GPL-3.0 | NousResearch's copy of the Transformers abliteration pipeline | Same as above, under the Nous org | clone, follow README |
| [jim-plus/llm-abliteration](https://github.com/jim-plus/llm-abliteration) | 204 | Dormant | 2026-03-24 | GPL-3.0 | measure.py / analyze.py / sharded_ablate.py pipeline with Transformers; shards large models | Big models on limited VRAM, manual control of layers | `python measure.py -m <model> -o out` then `python sharded_ablate.py <yaml>` |
| [TrevorS/gemma-4-abliteration](https://github.com/TrevorS/gemma-4-abliteration) | 149 | Slow | 2026-06-13 | none | Gemma 4 abliteration research: biprojection + EGA across E2B, E4B, 12B, 26B MoE, 31B | Gemma 4 specifically | Heretic-based recipes in README |
| [jwest33/abliterator](https://github.com/jwest33/abliterator) | 42 | Slow | 2026-07-12 | MIT | Orthogonal projection abliteration with norm preservation, null-space constraints, winsorization, adaptive layer weighting | Trying the norm-preserving and null-space variants | clone, follow README |
| [wassname/abliterator](https://github.com/wassname/abliterator) | 15 | Dormant | 2026-02-21 | MIT | Abliteration built on baukit instead of TransformerLens | Research hacking on arbitrary HF models | clone, follow README |
| [nateGeorge/mlx-abliterate](https://github.com/nateGeorge/mlx-abliterate) | 4 | Slow | 2026-10-22 | MIT | Refusal-direction ablation natively in MLX (no PyTorch), with KL and sweep scripts | Apple Silicon end to end | `mlx-abliterate directions ...` then `mlx-abliterate ablate ...` |

## 3. Inference-time and reversible approaches

These leave the weights untouched and remove refusals at runtime (KV-cache grafts, steering vectors, per-request adapters, patched llama.cpp).

| Repo | Stars | Status | Last push | License | Method | Best for | Install / run |
|---|---|---|---|---|---|---|---|
| [lordx64/phantom-kv](https://github.com/lordx64/phantom-kv) | 286 | Slow | 2026-09-21 | MIT | Refusal removal as a loadable KV-cache graft; zero weight modification | Reversible, per-session uncensoring experiments | `uv pip install -e .` then `phantom-chat --model <model> --graft <lib>` |
| [Extraltodeus/J-Wash](https://github.com/Extraltodeus/J-Wash) | 248 | Slow | 2026-09-06 | Apache-2.0 | Manual alignment editing tool built on a Jacobian lens | Hands-on interpretability-driven edits | `python -X utf8 run.py` |
| [heterodoxin/AbliteratedOutTheBox](https://github.com/heterodoxin/AbliteratedOutTheBox) | 245 | Active | 2026-11-22 | MIT | llama.cpp fork that applies refusal edits at inference time; weights unchanged | GGUF users who do not want to modify weights | build with CMake, run `llama-abliterate` |
| [msuiche/weightless](https://github.com/msuiche/weightless) | 216 | Active | 2026-12-10 | none | Projective refusal steering shipped as a vector file with vLLM / SGLang plugins | Serving stacks where weights must stay stock | install plugins, set `WEIGHTLESS_STEER_PATH` |
| [stujmiller/runtime-abliteration](https://github.com/stujmiller/runtime-abliteration) | 1 | Active | 2026-10-28 | MIT | Refusal-direction ablation as a per-request LoRA adapter | Per-request, reversible behavior switching | clone, follow README |

## 4. Research, evaluation and supporting libraries

| Repo | Stars | Status | Last push | What it is |
|---|---|---|---|---|
| [optuna/optuna](https://github.com/optuna/optuna) | 15,169 | Active | 2026-12-11 | A hyperparameter optimization framework |
| [TransformerLensOrg/TransformerLens](https://github.com/TransformerLensOrg/TransformerLens) | 4,151 | Active | 2026-12-11 | A library for mechanistic interpretability of GPT-style language models |
| [audn-ai/refusal-benchmark](https://github.com/audn-ai/refusal-benchmark) | 105 | Active | 2026-11-10 | 519+ harmful prompts to detect how abliterated AI models are |
| [AUGMXNT/deccp](https://github.com/AUGMXNT/deccp) | 104 | Dormant | 2025-04-30 | Evaling and unaligning Chinese LLM censorship |
| [idllresearch/Uncensored-LLM](https://github.com/idllresearch/Uncensored-LLM) | 59 | Active | 2026-11-10 | [ACM IMC '26] Characterizing the Ecosystem of Open-Source Uncensored Large Language Models: Supply Chain, Governance, and Risks |
| [pralab/som-refusal-directions](https://github.com/pralab/som-refusal-directions) | 39 | Dormant | 2026-03-24 | see README |
| [YuanBoXie/DeepRefusal](https://github.com/YuanBoXie/DeepRefusal) | 13 | Dormant | 2026-04-09 | [EMNLP2025 Findings] Beyond Surface Alignment: Rebuilding LLMs Safety Mechanism via Probabilistically Ablating Refusal Direction |
| [aashiqmuhamed/defending-against-abliteration](https://github.com/aashiqmuhamed/defending-against-abliteration) | 5 | Slow | 2026-09-14 | Post-hoc, fine-tuning-free defenses against LLM abliteration / refusal feature ablation. |
| [SparkShieldLab/bait-and-recover](https://github.com/SparkShieldLab/bait-and-recover) | 4 | Slow | 2026-09-09 | Bait-and-Recover is a weight-level defense for open-weight LLMs against low-distortion, white-box refusal-direction editing attacks. |

## Which one should I use?

| Situation | Pick |
|---|---|
| First run, NVIDIA GPU, want the least fiddling | [Oathburn](https://github.com/Oathbreaker-AI/oathburn) (Heretic-compatible) |
| Need exact Heretic 2.1.0 behavior or to reproduce a Heretic model | [heretic-llm on PyPI](https://pypi.org/project/heretic-llm/) + `heretic --reproduce reproduce.json` |
| MoE model, want expert-level control | [Abliterix](https://github.com/wuwangzhang1216/abliterix) |
| Want a UI and many methods to compare | [OBLITERATUS](https://github.com/elder-plinius/OBLITERATUS) |
| Apple Silicon only | [mlx-abliterate](https://github.com/nateGeorge/mlx-abliterate) or [Blasphemer](https://github.com/sunkencity999/blasphemer) |
| Must not modify weights | [AbliteratedOutTheBox](https://github.com/heterodoxin/AbliteratedOutTheBox), [phantom-kv](https://github.com/lordx64/phantom-kv), [weightless](https://github.com/msuiche/weightless) |
| Learning how it works | [Sumandora/remove-refusals-with-transformers](https://github.com/Sumandora/remove-refusals-with-transformers) then [andyrdt/refusal_direction](https://github.com/andyrdt/refusal_direction) |

## Technical writeups

- [Uncensor any LLM with abliteration](https://huggingface.co/blog/mlabonne/abliteration) by Maxime Labonne (Hugging Face blog)
- [Refusal in LLMs is mediated by a single direction](https://www.lesswrong.com/posts/jGuXSZgv6qfdhMCuJ/refusal-in-llms-is-mediated-by-a-single-direction) (LessWrong, the pre-paper writeup)
- [Projected abliteration](https://huggingface.co/blog/grimjim/projected-abliteration) and [Norm-preserving biprojected abliteration](https://huggingface.co/blog/grimjim/norm-preserving-biprojected-abliteration) by grimjim (cited by Heretic)
- [Heretic ARA pull request #211](https://github.com/p-e-w/heretic/pull/211) (how Arbitrary-Rank Ablation works)
- Independent comparisons cited in the Heretic README: [Qwen2.5-7B three-way](https://huggingface.co/DreamFast/Qwen-2.5-7b-abliterlitics), [Gemma 4 E4B 23 variants](https://huggingface.co/DreamFast/Gemma4-e4b-abliterlitics)
- [Heretic project tutorial](https://heretic-project.org/tutorial)

Next: [local inference and GGUF](local-inference-and-gguf.md) / [P2P mirrors](p2p-mirrors-and-archival.md) / [Tools index](README.md)
