# Local AI Servers on macOS — Complete Guide

A guide to running local LLM servers on macOS so Jurika and other OpenAI-compatible clients can connect to them.

> **Last verified:** April 2026  
> **Last updated:** December 2026

---

## Quick Comparison

| Server | Port | Mac Support | Difficulty | Best For |
|---|---|---|---|---|
| **llama.cpp** | 8080 | ✅ Intel + Apple Silicon | Easy | Power users, multiple models |
| **Ollama** | 11434 | ✅ Intel + Apple Silicon | Easiest | Beginners, simplest setup |
| **Jan** | 1337 | ✅ Intel + Apple Silicon | Medium | Desktop app + API |
| **LM Studio** | 1234 | ⚠️ Apple Silicon only | Easy | Desktop app + API |
| **vLLM** | 8000 | ❌ Not available for Intel Mac | N/A | Linux + NVIDIA GPU only |

---

## llama.cpp

**Port:** `http://localhost:8080`  
**Intel Mac:** ✅ Supported

llama.cpp is the most flexible option. It supports single-model mode and router mode (multiple models from one server). Models are downloaded directly from Hugging Face.

### Install

```bash
brew install llama.cpp
```

### Option A — Single Model

Run one model at a time. Stop and restart to switch models.

```bash
llama-server -hf bartowski/Llama-3.2-3B-Instruct-GGUF --port 8080
```

### Option B — Multiple Models (Router Mode)

Run multiple models from one server. Pre-download each model first, then start the router.

**Step 1 — Download models** (repeat for each model you want):
```bash
# Download model, then Ctrl+C once "model loaded" appears
llama-server -hf bartowski/Llama-3.2-3B-Instruct-GGUF --port 8081
llama-server -hf ggml-org/gemma-3-1b-it-GGUF --port 8081
```

**Step 2 — Start the router:**
```bash
llama-server --port 8080
```

The router auto-discovers all cached models and serves them from one endpoint. Jurika fetches `/v1/models` and sees all available models automatically.

> ⚠️ Router mode is marked experimental by the llama.cpp team.

### Connect Jurika

| Setting | Value |
|---|---|
| Base URL | `http://localhost:8080` |
| Models endpoint | `http://localhost:8080/v1/models` |
| Chat endpoint | `http://localhost:8080/v1/chat/completions` |
| API Key | Not required |

### Model Cache
Models are stored in `~/.cache/huggingface/hub/` after first download.

### Update
```bash
brew upgrade llama.cpp
```

---

## Ollama

**Port:** `http://localhost:11434`  
**Intel Mac:** ✅ Supported

The simplest option. Install, pull a model, done. Runs as a background service automatically.

### Install

Download from [ollama.com/download](https://ollama.com/download). Drag to Applications and launch.

### Pull a Model

```bash
ollama pull llama3.2        # 3B, ~2 GB — recommended starter
ollama pull gemma3:4b       # 4B, ~3 GB
ollama pull mistral         # 7B, ~4 GB
ollama pull qwen2.5:7b      # 7B, ~5 GB — multilingual
ollama pull deepseek-r1:7b  # 7B, ~5 GB — reasoning
```

Browse all 200+ models at [ollama.com/library](https://ollama.com/library).

### Verify

```bash
ollama list                          # show downloaded models
curl http://localhost:11434/api/tags # list via API
```

### Connect Jurika

| Setting | Value |
|---|---|
| Base URL | `http://localhost:11434` |
| Models endpoint | `http://localhost:11434/api/tags` |
| Chat endpoint | `http://localhost:11434/v1/chat/completions` |
| API Key | Not required |

### Notes
- Ollama starts automatically on login
- Models stored in `~/.ollama/models/`
- Adding a model: `ollama pull <model-name>`
- Removing a model: `ollama rm <model-name>`

---

## Jan

**Port:** `http://localhost:1337`  
**Intel Mac:** ✅ Supported (requires the fix below)

Jan is a desktop chat app that also exposes a local API server. Useful if you want both a UI and an API from the same tool.

### Install

Download from [jan.ai/download](https://jan.ai/download). Open the `.dmg` and drag Jan to Applications.

**Minimum requirements:**
- macOS 13.6 or later
- 8 GB RAM → up to 3B models
- 16 GB RAM → up to 7B models

### Intel Mac Fix *(Apple Silicon users skip this)*

Jan's llama-server requires OpenSSL from Homebrew. On Intel Macs, re-signing is required:

```bash
# Step 1 — Reinstall OpenSSL
brew reinstall openssl@3

# Step 2 — Re-sign OpenSSL libraries
sudo codesign --force --sign - /usr/local/opt/openssl@3/lib/libssl.3.dylib
sudo codesign --force --sign - /usr/local/opt/openssl@3/lib/libcrypto.3.dylib

# Step 3 — Re-sign Jan's llama-server binary
sudo codesign --force --sign - "/Users/YOUR_USERNAME/Library/Application Support/Jan/data/llamacpp/backends/b8795/macos-x64/build/bin/llama-server"
```

> Replace `YOUR_USERNAME` with your macOS username. The build number in the path (e.g. `b8795`) changes with Jan updates — check `~/Library/Application Support/Jan/data/llamacpp/backends/` for the current folder name after any update.

### Download a Model

1. Open Jan → **Hub** in the left sidebar
2. Search for and download a model
3. Jan warns you if a model exceeds your available RAM

### Start the API Server

1. Open Jan → click the **`</>`** icon in the left sidebar
2. Click **Start Server**
3. Server is ready when logs show: `JAN API listening at http://127.0.0.1:1337`

### Connect Jurika

| Setting | Value |
|---|---|
| Base URL | `http://localhost:1337` |
| Models endpoint | `http://localhost:1337/v1/models` |
| Chat endpoint | `http://localhost:1337/v1/chat/completions` |
| API Key | Not required |

### Notes
- Jan must be running with the server **started** before connecting Jurika
- The Intel Mac code signing fix must be **repeated after each Jan update**
- Jan data folder: `~/Library/Application Support/Jan/data/`

---

## LM Studio

**Port:** `http://localhost:1234`  
**Intel Mac:** ❌ Not supported (per LM Studio's official documentation)

LM Studio is a popular desktop app for running local models that also exposes an OpenAI-compatible local server. It has a polished UI and is widely used — however, **Intel-based Macs are officially not supported** per LM Studio's own system requirements page.

### macOS Intel Compatibility

This is not a version mismatch or a configuration issue — Intel Mac support is simply absent. LM Studio's documentation states explicitly: *"Intel-based Macs are currently not supported."*

> ⚠️ If you have an Intel Mac, use **llama.cpp**, **Ollama**, or **Jan** instead — all three are fully supported on Intel.

### If You Have Apple Silicon (M1/M2/M3/M4)

LM Studio works well on Apple Silicon. Download from [lmstudio.ai/download](https://lmstudio.ai/download), install the app, load a model, and start the local server from the **Developer** tab.

### Connect Jurika

| Setting | Value |
|---|---|
| Base URL | `http://localhost:1234` |
| Models endpoint | `http://localhost:1234/v1/models` |
| Chat endpoint | `http://localhost:1234/v1/chat/completions` |
| API Key | Not required |

### Test Connection

```bash
curl http://localhost:1234
```

---

## vLLM

**Port:** `http://localhost:8000`  
**Intel Mac:** ❌ Does not install

### What is vLLM?

vLLM is a high-throughput LLM inference server designed for production deployments. It exposes an **OpenAI-compatible API**, so if you do get it running, Jurika works with it the same way as the servers above — just point it at `http://localhost:8000`.

### macOS Support

Installing vLLM with pip on an Intel Mac fails:

```
ERROR: Could not find a version that satisfies the requirement vllm
ERROR: No matching distribution found for vllm
```

pip finds no installable macOS package for any vLLM version, so this is not a Python or pip version issue. vLLM does not publish prebuilt macOS packages for Intel Macs.

### Requirements to actually run vLLM

- Linux (Ubuntu 20.04+ recommended)
- NVIDIA GPU with CUDA 11.8+
- Python 3.9–3.12
- 8 GB+ VRAM

### If you have a Linux + NVIDIA setup

```bash
pip install vllm

# Start the server with a model
vllm serve meta-llama/Llama-3.2-3B-Instruct --port 8000
```

Then connect Jurika to `http://your-server:8000` with the same OpenAI-compatible settings as the other servers above.

### Mac recommendation

Use **llama.cpp**, **Ollama**, or **Jan** instead. All three are fully supported on macOS Intel and Apple Silicon, easy to install, and expose the same OpenAI-compatible API that vLLM would.

---

## All Server Connection Settings

| Server | Base URL | API Key | Mac Intel |
|---|---|---|---|
| llama.cpp | `http://localhost:8080` | Not required | ✅ |
| Ollama | `http://localhost:11434` | Not required | ✅ |
| Jan | `http://localhost:1337` | Not required | ✅ |
| LM Studio | `http://localhost:1234` | Not required | ❌ |
| vLLM | `http://localhost:8000` | Not required (if running) | ❌ |

All servers expose `/v1/models` and `/v1/chat/completions` endpoints following the OpenAI API convention. Any client that supports a custom OpenAI-compatible base URL, including Jurika, will work with all of them.

---

## Notes

- All Mac-compatible servers (llama.cpp, Ollama, Jan) use Metal GPU acceleration automatically on **Apple Silicon** — no configuration needed
- On **Intel Macs**, llama.cpp, Ollama, and Jan run on CPU only — fully functional but slower than Apple Silicon
- **LM Studio is Apple Silicon only** — Intel Mac users should use one of the three options above
- Keep all servers bound to `localhost` only — never expose local AI server ports to your network or the internet