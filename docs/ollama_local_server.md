# Running Ollama as a Local AI Server on macOS

A guide to setting up Ollama as a local LLM server on macOS, so Jurika and other OpenAI-compatible clients can connect to it at `http://localhost:11434`.

> **Last verified:** April 2026 — Ollama v0.21+  
> **Last updated:** December 2026

---

## Prerequisites

- macOS 14 Sonoma or later
- [Ollama](https://ollama.com) installed

---

## Step 1: Install Ollama

Download and install from [ollama.com/download](https://ollama.com/download). Mount the `.dmg` and drag Ollama to your Applications folder.

Once installed, Ollama runs automatically as a background service and appears in your menu bar.

### Verify Ollama is running

```bash
curl http://localhost:11434
```

Expected response:
```
Ollama is running
```

If you see a connection error, open the Ollama app from your Applications folder to start it.

---

## Step 2: Pull a Model

Ollama requires you to download models before use. Each model is pulled once and cached locally.

```bash
ollama pull llama3.2
```

This downloads the Llama 3.2 3B model (~2 GB). Once pulled, it's available immediately — no restart needed.

### Verify models are installed

```bash
ollama list
```

Expected output:
```
NAME               ID              SIZE    MODIFIED
llama3.2:latest    a80c4f17acd5    2.0 GB  Just now
```

---

## Step 3: Verify the API

```bash
curl http://localhost:11434/api/tags
```

Expected response:
```json
{
  "models": [
    {
      "name": "llama3.2:latest",
      "size": 2019393189
    }
  ]
}
```

If `models` is empty, go back to Step 2 and pull a model.

---

## Step 4: Connect Jurika

| Setting | Value |
|---|---|
| Base URL | `http://localhost:11434` |
| Models endpoint | `http://localhost:11434/api/tags` |
| Chat endpoint | `http://localhost:11434/v1/chat/completions` |
| API Key | Not required (leave blank or use any string) |

> ⚠️ Keep the server bound to `localhost` only. Do not expose port `11434` to your local network or the internet.

---

## Available Models

Pull any of the models below with `ollama pull <name>`. All models are downloaded once and cached locally in `~/.ollama/models/`.

### General Purpose (Text)

These are the most widely used models for everyday chat, writing, and reasoning tasks.

| Model | Pull Command | Size | Best For |
|---|---|---|---|
| Llama 3.2 3B | `ollama pull llama3.2` | ~2 GB | Fast, everyday tasks |
| Llama 3.2 1B | `ollama pull llama3.2:1b` | ~1 GB | Very low RAM |
| Llama 3.1 8B | `ollama pull llama3.1` | ~5 GB | Best all-round daily driver |
| Llama 3.1 70B | `ollama pull llama3.1:70b` | ~40 GB | High quality, large RAM |
| Llama 3.3 70B | `ollama pull llama3.3` | ~40 GB | Latest 70B from Meta |
| Mistral 7B | `ollama pull mistral` | ~4 GB | Fast, general purpose |
| Mistral Nemo 12B | `ollama pull mistral-nemo` | ~7 GB | Long context (128K) |
| Gemma 3 1B | `ollama pull gemma3:1b` | ~1 GB | Lightweight, fast |
| Gemma 3 4B | `ollama pull gemma3:4b` | ~3 GB | Good quality, low RAM |
| Gemma 3 12B | `ollama pull gemma3:12b` | ~8 GB | Higher quality |
| Gemma 3 27B | `ollama pull gemma3:27b` | ~17 GB | Best Gemma quality |
| Phi-4 14B | `ollama pull phi4` | ~9 GB | Strong reasoning, Microsoft |
| Qwen2.5 7B | `ollama pull qwen2.5:7b` | ~5 GB | Multilingual, 128K context |
| Qwen2.5 14B | `ollama pull qwen2.5:14b` | ~9 GB | Higher quality |
| Qwen2.5 32B | `ollama pull qwen2.5:32b` | ~20 GB | Very high quality |
| Qwen3 8B | `ollama pull qwen3:8b` | ~5 GB | Latest Qwen, thinking mode |
| Qwen3 14B | `ollama pull qwen3:14b` | ~9 GB | Strong reasoning |
| Qwen3 32B | `ollama pull qwen3:32b` | ~20 GB | Best Qwen quality |
| DeepSeek-R1 7B | `ollama pull deepseek-r1:7b` | ~5 GB | Reasoning/math |
| DeepSeek-R1 14B | `ollama pull deepseek-r1:14b` | ~9 GB | Better reasoning |
| DeepSeek-R1 32B | `ollama pull deepseek-r1:32b` | ~20 GB | High quality reasoning |

### Coding

Models fine-tuned specifically for code generation, completion, and debugging.

| Model | Pull Command | Size | Best For |
|---|---|---|---|
| Qwen2.5 Coder 7B | `ollama pull qwen2.5-coder:7b` | ~5 GB | Best coding model at this size |
| Qwen2.5 Coder 14B | `ollama pull qwen2.5-coder:14b` | ~9 GB | Higher quality code |
| Qwen2.5 Coder 32B | `ollama pull qwen2.5-coder:32b` | ~20 GB | Top coding quality |
| Code Llama 7B | `ollama pull codellama:7b` | ~4 GB | General coding |
| Code Llama 13B | `ollama pull codellama:13b` | ~8 GB | Better code quality |
| DeepSeek Coder 6.7B | `ollama pull deepseek-coder:6.7b` | ~4 GB | Strong code generation |

### Vision (Text + Image Input)

Models that accept image input alongside text.

| Model | Pull Command | Size | Notes |
|---|---|---|---|
| Llama 3.2 Vision 11B | `ollama pull llama3.2-vision:11b` | ~8 GB | Recommended for most machines |
| Llama 3.2 Vision 90B | `ollama pull llama3.2-vision:90b` | ~55 GB | Requires large RAM |
| Gemma 3 4B | `ollama pull gemma3:4b` | ~3 GB | Vision + text, very capable |
| Gemma 3 12B | `ollama pull gemma3:12b` | ~8 GB | Higher vision quality |
| Gemma 3 27B | `ollama pull gemma3:27b` | ~17 GB | Best vision quality |
| Qwen3.5 4B | `ollama pull qwen3.5:4b` | ~3 GB | Vision + thinking mode |
| LLaVA 7B | `ollama pull llava:7b` | ~4 GB | General visual understanding |
| LLaVA 13B | `ollama pull llava:13b` | ~8 GB | Better visual quality |
| MiniCPM-V 8B | `ollama pull minicpm-v` | ~6 GB | Efficient vision model |

### Embeddings

For use with RAG pipelines, semantic search, and vector databases.

| Model | Pull Command | Size | Notes |
|---|---|---|---|
| nomic-embed-text | `ollama pull nomic-embed-text` | ~274 MB | Most popular, large context |
| mxbai-embed-large | `ollama pull mxbai-embed-large` | ~670 MB | High quality embeddings |
| bge-m3 | `ollama pull bge-m3` | ~1.2 GB | Multilingual embeddings |

---

## Managing Models

```bash
# List all downloaded models
ollama list

# Check which models are currently loaded in memory
ollama ps

# Remove a model
ollama rm llama3.2

# Pull a specific size variant
ollama pull qwen2.5:14b
```

---

## Updating Ollama

Download the latest version from [ollama.com/download](https://ollama.com/download) and re-install, or use Homebrew if installed that way:

```bash
brew upgrade ollama
```

---

## Troubleshooting

### `curl: (7) Failed to connect to localhost port 11434`
Ollama is not running. Open the Ollama app from your Applications folder, or run `ollama serve` in a terminal.

### `{"models":[]}` — no models returned
No models have been pulled yet. Run `ollama pull llama3.2` to get started.

### Model loads but chat fails
The model ID used must match exactly what `ollama list` shows — including the tag (e.g. `llama3.2:latest`). Check the model name in Jurika's settings.

### Download interrupted
Ollama supports resumable downloads. Simply run `ollama pull <model>` again and it will resume from where it left off.

### Not enough memory
If Ollama crashes or runs very slowly, the model is too large for your available RAM. Try a smaller variant (e.g. switch from `llama3.1:70b` to `llama3.1:8b`) or a more aggressively quantized version.

---

## Notes

- Ollama starts automatically on login once installed.
- On **Apple Silicon** (M1–M4), Metal GPU acceleration is enabled automatically — no configuration needed.
- On **Intel Macs**, inference runs on CPU. Smaller models (1B–7B) work well; larger models will be slow.
- Models are stored in `~/.ollama/models/` and persist across restarts.
- Adding a new model is always just `ollama pull <model-name>` — Jurika will see it immediately.
- Browse the full model library at [ollama.com/library](https://ollama.com/library) — over 200 models available.