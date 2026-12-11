[Home](../README.md) / [Index](../INDEX.md) / [Models](../models/README.md) / [Tools](../tools/README.md) / [Guides](../guides/README.md) / [Papers](../papers/README.md)

# P2P mirrors and archival

Ways to keep open weights downloadable if a central hub delists, gates or loses a repo. Every site below returned HTTP 200 on 11 Dec 2026; GitHub stats from the API the same day.

| Project | Type | Site | Code | What it does |
|---|---|---|---|---|
| **Pirate Face** | BitTorrent mirror for HF models | [pirateface.co](https://pirateface.co) | [pirateface/pirateface_cli](https://github.com/pirateface/pirateface_cli) (35 stars, MIT) | `pf download org/model` pulls from seeders, checks files against Hugging Face SHA-256, falls back to HF; hooks into `transformers` / `hf download`; `pf keep` publishes a repo-to-magnet pointer on the DHT (BEP 44) |
| **OpenFace** | Archive protocol + seeder network + `HF_ENDPOINT` proxy | [openface.co](https://openface.co) | [openface-ai/openface](https://github.com/openface-ai/openface) (56 stars, MIT) | Deterministic BitTorrent v1+v2 (BEP-52) packs with HTTP WebSeeds; `openface pull <repo>`; `openface serve` + `export HF_ENDPOINT=...` for zero-code-change use with transformers / vLLM; forkable catalog snapshot |
| **ModelTorrent** | P2P open-weight hub (early) | [modeltorrent.pages.dev](https://modeltorrent.pages.dev) | [modeltorrent-foundation/mt](https://github.com/modeltorrent-foundation/mt) (1 star) | "Open-weight models, peer to peer. Hugging Face catalog UX." The `.com` domain only redirects to a parking lander, use the GitHub org |
| **modeltorrent (Rust CLI)** | BitTorrent CLI + seeding daemon + MCP server | n/a | [TheFreeIntelligenceCompany/modeltorrent](https://github.com/TheFreeIntelligenceCompany/modeltorrent) (4 stars) | Separate project with a similar name; Rust CLI and auto-seeder for open-weight models |
| **TorBox** | Cloud torrent / debrid service (paid tiers, free plan) | [torbox.app](https://torbox.app) | closed | Not AI-specific. Fetches a torrent into your cloud storage, then you download over HTTPS; useful when P2P ports are blocked |
| **Antseed** | P2P AI inference network | [antseed.com](https://antseed.com) | [Antseed/antseed](https://github.com/Antseed/antseed) (205 stars, GPL-3.0) | Not a weight mirror: providers sell inference directly to buyers. Listed for completeness on decentralized access |
| **Academic Torrents** | General research-data torrent index | [academictorrents.com](https://academictorrents.com) | n/a | Long-running tracker for datasets and papers; some model weights appear here |

## Offline mirroring with the official `hf` CLI

```bash
pip install -U huggingface_hub
# full snapshot of a repo into a folder you control
hf download huihui-ai/Huihui-Qwen3.5-9B-abliterated --local-dir ./mirror/Huihui-Qwen3.5-9B-abliterated

# only the quant you need from a GGUF repo
hf download mlabonne/gemma-3-12b-it-abliterated-v2-GGUF --include "*Q4_K_M*" --local-dir ./mirror/gemma3-12b-abl

# then run fully offline
export HF_HUB_OFFLINE=1
```

## Verify what you downloaded

- Keep the repo commit hash (`hf download` prints it; the cache stores it under `refs/`).
- Check `sha256sum` of each `.safetensors` / `.gguf` against the LFS hash shown on the Hugging Face file page.
- Both Pirate Face and OpenFace verify against Hugging Face SHA-256 when it is reachable, and against torrent piece hashes when it is not.

Next: [Tools index](README.md) / [Guides](../guides/README.md)
