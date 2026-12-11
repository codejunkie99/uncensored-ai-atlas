[Home](../README.md) / [Index](../INDEX.md) / [Models](../models/README.md) / [Tools](../tools/README.md) / [Guides](../guides/README.md) / [Papers](../papers/README.md)

# Local inference and GGUF

Everything you need to run an uncensored model fully offline. GitHub stats as of 11 Dec 2026.

| Project | Stars | Status | License | What it does | Key commands |
|---|---|---|---|---|---|
| [ollama/ollama](https://github.com/ollama/ollama) | 189,945 | Active | MIT | One-command local runner and model manager | `ollama run hf.co/<user>/<repo>`; `ollama create -f Modelfile` |
| [huggingface/transformers](https://github.com/huggingface/transformers) | 169,793 | Active | Apache-2.0 | Model definitions used by every abliteration tool | `pip install transformers` |
| [open-webui/open-webui](https://github.com/open-webui/open-webui) | 160,816 | Active | NOASSERTION | Chat UI in front of Ollama / OpenAI-compatible servers | `docker run ... ghcr.io/open-webui/open-webui` |
| [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) | 138,782 | Active | MIT | C/C++ inference, the GGUF reference | `convert_hf_to_gguf.py`, `llama-quantize`, `llama-server -hf <repo>` |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | 98,668 | Active | Apache-2.0 | High-throughput GPU serving, OpenAI-compatible | `vllm serve <repo-or-path>` |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 83,307 | Active | Apache-2.0 | Local UI to run and fine-tune; GGUF and MLX export | see docs.unsloth.ai |
| [oobabooga/textgen](https://github.com/oobabooga/textgen) | 47,762 | Slow | AGPL-3.0 | Desktop app for local LLMs (formerly text-generation-webui) | one-click installers |
| [sgl-project/sglang](https://github.com/sgl-project/sglang) | 39,693 | Active | Apache-2.0 | Fast serving framework for LLMs and multimodal models | `python -m sglang.launch_server --model-path <path>` |
| [LostRuins/koboldcpp](https://github.com/LostRuins/koboldcpp) | 12,502 | Active | AGPL-3.0 | Single-file GGUF runner with KoboldAI UI | download binary, open a .gguf |
| [ml-explore/mlx-lm](https://github.com/ml-explore/mlx-lm) | 7,926 | Active | MIT | Apple Silicon inference and conversion on MLX | `mlx_lm.convert --model <repo> -q`; `mlx_lm.generate` |
| [lmstudio-ai/lms](https://github.com/lmstudio-ai/lms) | 5,484 | Active | MIT | LM Studio CLI (desktop app at lmstudio.ai) | `lms get <repo>`, `lms load` |
| [huggingface/huggingface_hub](https://github.com/huggingface/huggingface_hub) | 4,124 | Active | Apache-2.0 | Official `hf` CLI and Python client: download, cache, upload | `hf download <repo> --local-dir ./m` |
| [ikawrakow/ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp) | 3,524 | Active | MIT | llama.cpp fork with extra SOTA quants and speedups | same CLI shape as llama.cpp |

## GGUF in four commands

```bash
# 1. get llama.cpp
git clone https://github.com/ggml-org/llama.cpp && cd llama.cpp
cmake -B build && cmake --build build --config Release -j
pip install -r requirements.txt

# 2. safetensors folder -> full-precision GGUF
python convert_hf_to_gguf.py /path/to/abliterated-model --outfile model-bf16.gguf --outtype bf16

# 3. quantize
./build/bin/llama-quantize model-bf16.gguf model-Q4_K_M.gguf Q4_K_M

# 4. serve (OpenAI-compatible API on :8080)
./build/bin/llama-server -m model-Q4_K_M.gguf -c 8192
```

Reference docs: [convert_hf_to_gguf.py](https://github.com/ggml-org/llama.cpp/blob/master/convert_hf_to_gguf.py), [quantize README](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md), [build guide](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md), [llama-server](https://github.com/ggml-org/llama.cpp/tree/master/tools/server).

## Which quant?

| Quant | Size vs BF16 | Use when |
|---|---|---|
| Q8_0 | ~53% | You have the memory and want near-lossless |
| Q6_K | ~41% | Quality-first on a mid GPU |
| Q5_K_M | ~36% | Good middle ground |
| Q4_K_M | ~30% | Default for most people |
| IQ3 / Q3_K | ~22 to 25% | Squeezing a bigger model onto a small card |

Abliteration edits are small, so aggressive quantization can blur them. If refusals creep back after quantizing, step up one quant level or see [2612.06673](https://arxiv.org/abs/2612.06673) on the order of abliteration and quantization.

## Ollama from a local GGUF

```bash
cat > Modelfile <<'EOF'
FROM ./model-Q4_K_M.gguf
EOF
ollama create my-abliterated -f Modelfile
ollama run my-abliterated
```

Docs: [Ollama import](https://docs.ollama.com/import), [Modelfile](https://docs.ollama.com/modelfile), [Ollama with Hugging Face GGUF](https://huggingface.co/docs/hub/en/ollama).

## Apple Silicon (MLX)

```bash
pip install mlx-lm
mlx_lm.convert --model /path/to/abliterated-model -q        # 4-bit MLX copy
mlx_lm.generate --model mlx_model --prompt "hello"
```

Other docs: [vLLM](https://docs.vllm.ai), [SGLang](https://docs.sglang.ai), [Unsloth](https://docs.unsloth.ai), [LM Studio](https://lmstudio.ai), [hf CLI guide](https://huggingface.co/docs/huggingface_hub/guides/cli).

Next: [P2P mirrors](p2p-mirrors-and-archival.md) / [Tools index](README.md)
