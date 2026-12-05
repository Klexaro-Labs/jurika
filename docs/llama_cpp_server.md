# Running llama.cpp as a Local AI Server on macOS

A guide to setting up llama.cpp as a local LLM server on macOS, so Jurika and other OpenAI-compatible clients can connect to it via the API at `http://localhost:8080`.

> **Last verified:** April 2026 — llama.cpp build b8913+  
> **Last updated:** December 2026 

---

## Prerequisites

- macOS (Apple Silicon or Intel)
- [Homebrew](https://brew.sh) installed

---

## Step 1: Install llama.cpp

```bash
brew install llama.cpp
```

Verify the installation:

```bash
llama-server --version
```

> **Note:** The Homebrew formula tracks upstream releases automatically. Run `brew upgrade llama.cpp` at any time to update.

---

## Step 2: Connect Jurika

Before starting the server, configure Jurika (or any OpenAI-compatible client) to point to llama.cpp's **OpenAI-compatible API**:

| Setting | Value |
|---|---|
| Base URL | `http://localhost:8080` |
| Models endpoint | `http://localhost:8080/v1/models` |
| Chat endpoint | `http://localhost:8080/v1/chat/completions` |
| API Key | Not required (leave blank or use any string) |

> ⚠️ Keep the server bound to `localhost` only. Do not expose port `8080` to your local network or the internet.

---

## Approach A — Single Model Runner

**Best for:** Getting started quickly, using one model at a time.

Run one command and you're live. llama.cpp downloads the model from Hugging Face automatically on first run and starts the server immediately.

### Start the server

```bash
llama-server -hf bartowski/Llama-3.2-3B-Instruct-GGUF --port 8080
```

You should see:

```
main: model loaded
main: server is listening on http://127.0.0.1:8080
main: starting the main loop...
```

Jurika will now show the model as available. To use a different model, stop the server (Ctrl+C) and run a new command with a different `-hf` value.

### Verify it's working

```bash
curl http://localhost:8080/v1/models
```

### Available models

**Text-only models:**

| Model | Command | RAM |
|---|---|---|
| Llama 3.2 3B Instruct | `llama-server -hf bartowski/Llama-3.2-3B-Instruct-GGUF --port 8080` | ~2 GB |
| Llama 3.2 1B Instruct | `llama-server -hf bartowski/Llama-3.2-1B-Instruct-GGUF --port 8080` | ~1 GB |
| Llama 3.3 70B Instruct | `llama-server -hf bartowski/Llama-3.3-70B-Instruct-GGUF --port 8080` | ~40 GB |
| Mistral 7B Instruct | `llama-server -hf bartowski/Mistral-7B-Instruct-v0.3-GGUF --port 8080` | ~4 GB |
| Gemma 3 1B | `llama-server -hf ggml-org/gemma-3-1b-it-GGUF --port 8080` | ~1 GB |
| Qwen2.5 7B Instruct | `llama-server -hf bartowski/Qwen2.5-7B-Instruct-GGUF --port 8080` | ~5 GB |
| DeepSeek R1 7B | `llama-server -hf bartowski/DeepSeek-R1-Distill-Qwen-7B-GGUF --port 8080` | ~5 GB |

**Vision models (text + image input):**

> The `-hf` flag automatically downloads both the model and its vision projector file.

| Model | Command | RAM |
|---|---|---|
| Gemma 3 4B Vision | `llama-server -hf ggml-org/gemma-3-4b-it-GGUF --port 8080` | ~3 GB |
| Gemma 3 12B Vision | `llama-server -hf ggml-org/gemma-3-12b-it-GGUF --port 8080` | ~8 GB |
| Gemma 3 27B Vision | `llama-server -hf ggml-org/gemma-3-27b-it-GGUF --port 8080` | ~18 GB |
| Gemma 4 E2B | `llama-server -hf ggml-org/gemma-4-E2B-it-GGUF --port 8080` | ~2 GB |
| Gemma 4 E4B | `llama-server -hf ggml-org/gemma-4-E4B-it-GGUF --port 8080` | ~4 GB |
| Llama 3.2 11B Vision | `llama-server -hf ggml-org/Llama-3.2-11B-Vision-Instruct-GGUF --port 8080` | ~8 GB |
| Llama 3.2 90B Vision | `llama-server -hf ggml-org/Llama-3.2-90B-Vision-Instruct-GGUF --port 8080` | ~55 GB |
| Qwen2-VL 7B | `llama-server -hf ggml-org/Qwen2-VL-7B-Instruct-GGUF --port 8080` | ~5 GB |
| Qwen2.5-VL 7B | `llama-server -hf ggml-org/Qwen2.5-VL-7B-Instruct-GGUF --port 8080` | ~5 GB |
| Qwen2.5-VL 32B | `llama-server -hf ggml-org/Qwen2.5-VL-32B-Instruct-GGUF --port 8080` | ~20 GB |
| Mistral Small 3.1 24B | `llama-server -hf ggml-org/Mistral-Small-3.1-24B-Instruct-2503-GGUF --port 8080` | ~15 GB |
| Pixtral 12B | `llama-server -hf ggml-org/pixtral-12b-GGUF --port 8080` | ~8 GB |
| SmolVLM 256M | `llama-server -hf ggml-org/SmolVLM-256M-Instruct-GGUF --port 8080` | ~0.5 GB |
| SmolVLM 500M | `llama-server -hf ggml-org/SmolVLM-500M-Instruct-GGUF --port 8080` | ~1 GB |

**Audio + vision models:**

| Model | Command | RAM |
|---|---|---|
| Qwen2.5 Omni 3B | `llama-server -hf ggml-org/Qwen2.5-Omni-3B-GGUF --port 8080` | ~3 GB |
| Qwen2.5 Omni 7B | `llama-server -hf ggml-org/Qwen2.5-Omni-7B-GGUF --port 8080` | ~5 GB |

> **Note:** Gemma 3 1B and Llama 3.2 1B/3B are text-only. Vision requires the larger variants listed above.

---

## Approach B — Multiple Models Runner (Router Mode)

**Best for:** Running several models from one server, switching between them without restarting.

Router mode is built into llama.cpp. One server, one port, many models — Jurika picks which model to use by name. No port juggling, no restarts.

> ⚠️ Router mode is currently marked **experimental** by the llama.cpp team.

### Step 1 — Download your models first

Router mode only serves models already in your local cache. Download each model you want by running it briefly on a temporary port, then stopping it once downloaded:

```bash
# Download model 1
llama-server -hf bartowski/Llama-3.2-3B-Instruct-GGUF --port 8081
# Wait for "model loaded", then press Ctrl+C

# Download model 2
llama-server -hf ggml-org/gemma-3-1b-it-GGUF --port 8081
# Wait for "model loaded", then press Ctrl+C
```

Repeat for as many models as you want. Each model is cached locally and only downloaded once.

### Step 2 — Start the router

```bash
llama-server --port 8080
```

The server will print all discovered models on startup:

```
srv  load_models: Available models (2):
srv  load_models:     bartowski/Llama-3.2-3B-Instruct-GGUF:Q4_K_M
srv  load_models:     ggml-org/gemma-3-1b-it-GGUF:Q4_K_M
main: router server is listening on http://127.0.0.1:8080
main: NOTE: router mode is experimental
```

No model is loaded into memory yet — they load on demand when first requested.

### Step 3 — Connect Jurika

Point Jurika to `http://localhost:8080` as usual. It will fetch `/v1/models` and automatically show all available models. No extra configuration needed.

### How it works

When Jurika sends a request for a model, the router loads it into memory and handles the request. The model stays loaded for subsequent requests. Up to 4 models can be loaded simultaneously by default — the least-recently-used model is unloaded automatically when the limit is reached.

### Adding more models later

Stop the router (Ctrl+C), download the new model on port 8081 as shown in Step 1, then restart the router. It picks up the new model automatically.

---

## Quantization Guide

You don't need to specify a quantization level — llama.cpp defaults to `Q4_K_M` automatically. For those who want control:

| Quantization | Quality | Size | Use When |
|---|---|---|---|
| `Q2_K` | Lowest | Smallest | Very limited RAM only |
| `Q4_K_M` | Good | Medium | **Default — recommended for most** |
| `Q8_0` | High | Large | Best quality, plenty of RAM |

To specify a quant explicitly, append it to the model name:
```bash
llama-server -hf bartowski/Llama-3.2-3B-Instruct-GGUF:Q8_0 --port 8080
```

---

## Model Cache Location

Models are stored locally after first download and never re-downloaded. The default cache on macOS is:

```
~/.cache/huggingface/hub/
```

To list all cached models:

```bash
llama-server --cache-list
```

To store models in a custom location, set `LLAMA_CACHE` before running the server:

```bash
export LLAMA_CACHE=/Volumes/MyDrive/models
llama-server --port 8080
```

> ⚠️ If you used an older version of llama.cpp, models previously cached at `~/.cache/llama.cpp/` are migrated to the HuggingFace path automatically on first launch.

---

## Updating llama.cpp

```bash
brew upgrade llama.cpp
```

---

## Troubleshooting

### `command not found: llama-server`
Run `brew install llama.cpp` and ensure Homebrew's bin is in your PATH.

### `curl: (7) Failed to connect to localhost port 8080`
The server is not running. Start it using Approach A or B above.

### Model download fails or is slow
Hugging Face downloads can be large (1–55 GB). Ensure you have enough disk space and a stable connection.

### Port 8080 already in use
Change `--port 8080` to `--port 8081` (or any free port) and update the base URL in Jurika to match.

### Router mode: "model not found" error
The model is not in your local cache yet. Download it first using Approach A on a temporary port (e.g. 8081), then restart the router.

### Vision model not responding to images
Only vision-capable models support image input. Text-only models (Llama 3.2 1B/3B, Gemma 3 1B) ignore images entirely. Use a model from the Vision models table above.

### Model not found after upgrading llama.cpp
The cache moved from `~/.cache/llama.cpp/` to `~/.cache/huggingface/hub/` in recent builds. Check the new location or re-download with `-hf`.

---

## Notes

- On **Apple Silicon** (M1/M2/M3/M4), Metal GPU acceleration is enabled automatically — no configuration needed. Expect 50–120 tokens/second on 7–8B models.
- On **Intel Macs**, the server runs on CPU only. Speeds will be lower but fully functional.
- The server must be running **before** enabling it in Jurika or any other client app.
- Both Approach A and B use the same connection settings (`http://localhost:8080`).
- The server exposes both an **OpenAI-compatible API** and an **Anthropic Messages API**-compatible endpoint.