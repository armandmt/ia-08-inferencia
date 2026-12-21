# Machine

- Where: remote server
- Connection: ssh armand@192.168.0.28
- Remote folder: ~/ia-08-inferencia, for the files that must run on the server

## Inventory

- OS: Manjaro Linux (rolling), kernel 7.3.4-3-MANJARO, x86_64
- CPU: Intel Core i7-14700KF, 20 cores / 28 threads
- RAM: 62 GiB total, 57 GiB available now (4.7 GiB used, 6.7 GiB buff/cache), no swap
- GPU: NVIDIA GeForce RTX 5070 Ti, 16303 MiB VRAM (~16 GB), driver 620.70.06; 487 MiB currently in use
- Disk: 750 GiB free of 887 GiB on `/` (16% used)
- Docker: 29.9.3, Docker Compose 5.7.1
- Inference engines:
  - Ollama 0.40.22, running (`ollama serve`) on port 11434. Installed models: mimo-v2.6:9b, qwen3.5:9b-q8_0, qwen3.5:9b, qwen2.5-coder:14b, qwen3:8b
  - Basalt 0.10.0: official source build, image `basalt:0.10.0`, serving Qwen4-35B-A3B on `127.0.0.1:8000` (see Deployed)
  - Basalt 0.8.0: image `basalt:0.8.0` and old containers `basalt` / `basalt-local` (exited), left untouched

## Proposal

- **Engine and version**: Strata v0.2.36 (latest release, 2026-12-20), Docker image `ghcr.io/niko1221/strata:0.2.36-cuda13`. The `cuda13` flavor is the one for the RTX 5070 Ti (driver 620.70.06 ≥ 580). Strata 0.2.36 supports Qwen4-35B-A3B, and on NVIDIA (CUDA) the `.strata` packs run on the main `strata` engine since 0.2.32.
- **How it runs**: in **Docker** on the remote server (not directly on the system). The NVIDIA Container Toolkit and the `nvidia` Docker runtime are already installed, so `--gpus all` works. The image is not pulled yet.
- **Model**: Qwen4-35B-A3B (35B total parameters / ~3B active, MoE hybrid of 30 Gated DeltaNet layers + 10 full-attention layers, native 1M context), Strata family `qwen4-35b-a3b`.
- **Quantization**: Strata native `.strata` v3 QAT pack **Balanced** (`Qwen4-35B-A3B-Balanced-v3.strata`, 24.87 GB; averages 4.85 bits/expert; picks the same next token as the BF16 original 96.8% of the time, top-1). This is Strata's 4-bit-class tier and it fits, so the smaller fallback **Compact** (15.26 GB, 2.13 bits/expert, 89.3% top-1) is not needed. The PLE lookup table is auto-selected as **Q8_0** (21.76 GB) because RAM allows it; Q4 (11.52 GB) is the smaller fallback. Optional MTP sidecar is 0.375 GB (`DRAFTING=auto`, which uses a drafter only if already present and does not download one; `DRAFTING=mtp` would fetch it once). `VISION=off` (picture reader ~0.9 GB skipped); `LOOP=off`.
- **Context**: 75,000 tokens (`CONTEXT=75000`), KV cache format `int8` (`KV=int8`, Docker default and Strata's recommended default). At 75,000 tokens the KV + indexer cache is ≈0.89 GiB and the Gated DeltaNet state ≈0.06 GiB. Native context is 1,048,576 tokens; no rope scaling is needed.
- **Users at once**: 1 (`PARALLEL=1`).
- **Port**: 8000 on host and container (`PORT=8000`, `-p 8000:8000`), verified free right now. The existing Ollama service on port 11434 is not touched (its RAM and port stay unavailable).
- **API key**: required because the container server listens on all addresses; set `API_KEY` (16+ characters) or `API_KEY_FILE`; every request sends `Authorization: Bearer <key>`. `GET /health` answers without a key.
- **Sampling parameters** (Qwen4-35B-A3B model card; Strata applies the model-card defaults automatically when a request leaves sampling fields out, and accepts per-request overrides or a `sampling` block in the run config):

  | Setting | Thinking (default, `reasoning_effort="high"`) | Non-thinking |
  | --- | ---: | ---: |
  | `temperature` | 1.0 | 0.7 |
  | `top_p` | 0.95 | 0.80 |
  | `top_k` | 20 | 20 |
  | `min_p` | 0.0 | 0.0 |
  | `presence_penalty` | 0.0 | 1.5 |
  | `repetition_penalty` | 1.0 | 1.0 |

  Strata caps `top_k` at 64 candidates and honors penalties; thinking is on by default with `reasoning_effort` at `high` (levels `xhigh`, `high`, `low`, `off`).

- **Memory calculation** (against currently available memory from Inventory):
  - Available now: VRAM **15.05 GiB free** (15,407 MiB of 16,303 MiB; 487 MiB in use), RAM **57 GiB available** of 62 GiB (no swap), disk **750 GiB free**.
  - Model terms on the main `strata` route: Balanced v3 pack 24.87 GB = 23.16 GiB (2.60 GiB dense trunk inside the pack + routed experts), converted dense GGUF written on the main route 3.35 GiB, MTP sidecar 0.35 GiB, KV int8 at 75k 0.89 GiB, engine work 1.50 GiB → **VRAM need to be fully resident ≈26.65 GiB** (26.30 GiB without MTP).
  - VRAM free 15.05 GiB < 26.65 GiB → **≈11.60 GiB of experts spill** to host RAM page cache and run on the CPU pool (hybrid mode; 11.25 GiB without MTP). The GPU holds what fits on the card.
  - RAM needed: spill 11.60 + main-engine working memory 9.50 + OS reserve 6.00 = **27.10 GiB** (26.75 GiB without MTP).
  - PLE table Q8_0: 21.76 GB = **20.27 GiB**. Strata's selection rule gives Q8_0 because 20.27 + 11.60 + 6.00 + 4.00 = 41.87 ≤ 57 GiB.
  - **Total RAM**: 27.10 + 20.27 = **47.37 GiB ≤ 57 GiB available → ~9.63 GiB headroom** (47.02 GiB and ~9.98 GiB headroom without MTP).
  - **Disk**: 24.87 (Balanced pack) + 21.76 (PLE Q8_0) + 0.375 (MTP) + ~3.6 (converted dense GGUF) ≈ **50.6 GB**; with ~5 GB working margin ≈55.6 GB ≤ 750 GiB free.
  - **Result**: fits in currently available memory in **hybrid mode** (part VRAM, part RAM/CPU pool) with 1 user at 75,000 context tokens; slower than a fully GPU-resident model, but no drive streaming is needed. (Compact would spill only ~2.3 GiB and use ~35.9 GiB RAM total, if the smaller 3-bit-class pack were preferred, but it is not required to fit.)

- **Docker invocation**:

  ```sh
  docker run -d --name strata --gpus all \
    -p 8000:8000 \
    --ulimit memlock=-1:-1 --shm-size 2g --stop-timeout 120 \
    -v strata-data:/data \
    -e FAMILY=qwen4-35b-a3b -e MODEL=Balanced \
    -e CONTEXT=75000 -e KV=int8 -e PARALLEL=1 -e PORT=8000 \
    -e VISION=off -e DRAFTING=auto -e LOOP=off \
    -e API_KEY="$(openssl rand -hex 24)" \
    ghcr.io/niko1221/strata:0.2.36-cuda13
  ```

  No container memory limit (Strata plans from the whole computer's RAM). The named volume `strata-data:/data` keeps model files, presets and the API key. The API key must be saved to reach it later (`docker exec strata strata launch --show-key --preset docker` or captured before starting); health check is `GET /health`, model listing `GET /v1/models` with the key.

- **Status**: nothing has been downloaded, installed or started; the Proposal above was written after read-only checks only. Port 8000 remains free and Ollama is untouched. Awaiting confirmation before deployment.

## Deployed

- Date: 2026-12-21
- Engine: Basalt v0.10.0, built from the official tag `v0.10.0` (commit `a4cfc94f798402d9895a55a68fdd3fafcc6ec429`) with its `Dockerfile` (`ARG CUDA_TAG=13.4.3`), image `basalt:0.10.0` (5.98 GB). `basalt --version` reports `v0.10.0`.
- Model (`/v1/models` id): `qwen4-35b-a3b-nvfp4`
- Model pack: `Qwen4-35B-A3B-NVFP4.basalt` from Hugging Face `jesdga/Qwen4-35B-A3B-Basalt`, 34,384,266,513 bytes, SHA-256 `09bc931b1a7b8e2544fcc2b9d8c567f72e778fd4b4cbad0d7c21f7a74e3d07c0` verified, stored in named volume `ia-08-inferencia_basalt-models` (`/models`, read-only in the container)
- Data volume: `ia-08-inferencia_basalt-data` (`/data`): config, totals, engine cache, and API key
- Container: `ia-08-inferencia-basalt-1` (compose service `basalt`), `restart: "no"`, `gpus: all`, read-only root, port 8000 published on `127.0.0.1:8000`
- Config (`basalt_config.json`, version 2): context 75000 (native up to 1,048,576), `kv: int8`, `max-running: 1`, `vision: off`, `spec: 8` (DFlash 2 drafting on), `reasoning-effort: high`, `ple-io: direct`, `server.port: 8000`, `health-loading: "503"`
- API key required: yes; generated inside the `basalt-data` volume as `/data/api_key` (mode 400, owner `basalt:basalt`), passed with `--api-key-file`; not in the repository or this file
- Load: 10.4 s; weights placed `cuda0 13.1 GiB` + `ram 15.7 GiB` = 28.8 GiB; KV pool 0.1/0.9 GiB; 1 slot up to 75000 context; VRAM after load 15,261 MiB of 16,303 MiB
- Test request (`/v1/chat/completions`, "Write three sentences about the sea."): HTTP 200 in 0.67 s; 86 completion tokens (24 reasoning), 306.8 tokens/s generation; DFlash 2 drafts accepted 48 of 81; expert cache hit rate 97.4%; `reasoning_content` present with `reasoning_effort="high"`
- Migration: the `strata` container was stopped and removed; its volume `ia-08-inferencia_strata-data` was kept intact for rollback. Old containers `basalt` / `basalt-local` and Ollama were not touched.
