# Running Jan as a Local AI Server on macOS

A guide to setting up Jan AI as a local LLM server on macOS, so Jurika and other OpenAI-compatible clients can connect to it via the API at `http://localhost:1337`.

> **Last verified:** April 2026 — Jan v0.7.9+  
> **Last updated:** December 2026

---

## ⚡ Quick Fixes (Intel Mac)

> **Apple Silicon (M1/M2/M3/M4) users can skip this section entirely.**

If your model fails to start on an Intel Mac, this is almost always the cause. Fix it before anything else.

### "Failed to start model" / `dyld: Library not loaded: libssl.3.dylib`

Run these commands in order:

```bash
# 1. Reinstall OpenSSL
brew reinstall openssl@3

# 2. Re-sign the OpenSSL libraries
sudo codesign --force --sign - /usr/local/opt/openssl@3/lib/libssl.3.dylib
sudo codesign --force --sign - /usr/local/opt/openssl@3/lib/libcrypto.3.dylib

# 3. Find your current build number
ls ~/Library/Application\ Support/Jan/data/llamacpp/backends/
# Output will be something like: b8892

# 4. Re-sign Jan's llama-server (replace YOUR_USERNAME and YOUR_BUILD_NUMBER)
sudo codesign --force --sign - "/Users/YOUR_USERNAME/Library/Application Support/Jan/data/llamacpp/backends/YOUR_BUILD_NUMBER/macos-x64/build/bin/llama-server"
```

Then restart Jan and try loading the model again.

> ⚠️ After every Jan update, the build number changes and step 4 must be repeated. Run step 3 to find the new folder name.

---

### `curl: (7) Failed to connect to localhost port 1337`

The Jan API server is not running. Open Jan → click the `</>` icon in the left sidebar → click **Start Server**.

---

### `Cannot get endpoint for unknown model: jan/Jan-v3.5-4B-Q4_K_XL`

Your client is sending a prefixed model ID. Use the raw model ID only:

```
✅ Jan-v3.5-4B-Q4_K_XL
❌ jan/Jan-v3.5-4B-Q4_K_XL
```

---

### `404 - No running session found for model`

The model is not loaded. Open a chat with it in Jan's UI first to load it, then retry.

---

### Port 1337 already in use

```bash
lsof -i :1337
kill -9 <PID>
```

Or change Jan's port in **Settings → Local API Server → Port**.

---

## Full Setup Guide

---

## Prerequisites

- macOS 13.6 or later (macOS 14+ recommended)
- [Jan AI](https://jan.ai) installed
- [Homebrew](https://brew.sh) installed (required for Intel Mac fix above)
- At least one model downloaded inside Jan

**Minimum RAM requirements:**
- 8 GB → up to 3B parameter models
- 16 GB → up to 7B parameter models
- 32 GB → up to 13B parameter models

**Performance note:**
- **Apple Silicon (M1/M2/M3/M4):** Metal GPU acceleration enabled automatically — fast inference
- **Intel Mac:** CPU only — fully functional but slower

---

## Step 1: Install Jan

Download the universal installer from [jan.ai/download](https://jan.ai/download). Open the `.dmg` file and drag Jan to your Applications folder.

---

## Step 2: Fix the OpenSSL Dependency *(Intel Mac only)*

> **Apple Silicon users can skip this step entirely.**

On Intel Macs, Jan's `llama-server` binary depends on OpenSSL from Homebrew. The library may fail to load due to a code signature mismatch. Fix this by reinstalling OpenSSL and re-signing the libraries.

### 2a. Reinstall OpenSSL via Homebrew

```bash
brew reinstall openssl@3
```

### 2b. Re-sign the OpenSSL libraries

```bash
sudo codesign --force --sign - /usr/local/opt/openssl@3/lib/libssl.3.dylib
sudo codesign --force --sign - /usr/local/opt/openssl@3/lib/libcrypto.3.dylib
```

> You will be prompted for your Mac password.

---

## Step 3: Re-sign the Jan llama-server Binary *(Intel Mac only)*

> **Apple Silicon users can skip this step entirely.**

Even after fixing OpenSSL, macOS may reject the `llama-server` binary itself due to a Team ID mismatch. Re-sign it with an ad-hoc signature.

### 3a. Find your current build folder

```bash
ls ~/Library/Application\ Support/Jan/data/llamacpp/backends/
```

This outputs a build number like `b8892`. Use that in the next step.

### 3b. Re-sign the binary

```bash
sudo codesign --force --sign - "/Users/YOUR_USERNAME/Library/Application Support/Jan/data/llamacpp/backends/YOUR_BUILD_NUMBER/macos-x64/build/bin/llama-server"
```

> Replace `YOUR_USERNAME` with your macOS username (e.g. `john`) and `YOUR_BUILD_NUMBER` with the value from step 3a (e.g. `b8892`).

**Why this is needed:** macOS enforces that all binaries and their linked libraries share the same code signing Team ID. Jan ships with a pre-signed binary, but Homebrew's OpenSSL is signed differently — causing the model to fail on launch.

> ⚠️ After each Jan update, the build number changes and this step must be repeated. Run step 3a again to find the new folder.

---

## Step 4: Download a Model in Jan

1. Open Jan
2. Go to the **Hub** in the left sidebar
3. Search for and download a model — recommended starters:
   - `Jan v3.5 4B Q4_K_XL` — Jan's own optimised model, great all-rounder
   - `Llama 3.2 3B` — fast and lightweight
   - `Gemma 3 4B` — good quality, low RAM
4. Wait for the download to complete

**You can also import any GGUF model from Hugging Face:**
1. Copy the Hugging Face model ID (e.g. `bartowski/Llama-3.2-3B-Instruct-GGUF`)
2. Paste it into the Hub search bar in Jan
3. Jan will find and download the matching GGUF file

---

## Step 5: Start the Local API Server

1. Open Jan
2. Click the **Local API Server** icon in the left sidebar (looks like `</>`)
3. Click **Start Server**
4. The server is ready when you see: *JAN API listening at http://127.0.0.1:1337*

### Verify the server is running

```bash
curl http://localhost:1337/v1/models
```

Expected response:

```json
{
  "data": [
    {
      "id": "Jan-v3.5-4B-Q4_K_XL",
      "object": "model",
      "owned_by": "llama.cpp"
    }
  ],
  "object": "list"
}
```

If you get `Connection refused`, the server is not running — go back to the start of this step.

---

## Step 6: Connect Jurika

Jan exposes an **OpenAI-compatible API**, so Jurika, like any client that supports OpenAI-style endpoints, can connect to it.

| Setting | Value |
|---|---|
| Base URL | `http://localhost:1337` |
| Models endpoint | `http://localhost:1337/v1/models` |
| Chat endpoint | `http://localhost:1337/v1/chat/completions` |
| API Key | Not required (leave blank or use any string) |

> ⚠️ Keep the server bound to `localhost` only. Do not expose port `1337` to your local network or the internet.

**Note for Flutter / OpenAI SDK clients:** Use the raw model ID (e.g. `Jan-v3.5-4B-Q4_K_XL`). Do not include a provider prefix like `jan/` — this will cause a `Cannot get endpoint for unknown model` error.

---

## Available Models

### General Purpose

| Model | Hub Search Term | RAM |
|---|---|---|
| Jan v3.5 4B | `Jan v3.5` | ~3 GB |
| Llama 3.2 3B | `Llama 3.2 3B` | ~2 GB |
| Llama 3.2 1B | `Llama 3.2 1B` | ~1 GB |
| Llama 3.1 8B | `Llama 3.1 8B` | ~5 GB |
| Mistral 7B | `Mistral 7B` | ~4 GB |
| Gemma 3 1B | `Gemma 3 1B` | ~1 GB |
| Gemma 3 4B | `Gemma 3 4B` | ~3 GB |
| Qwen2.5 7B | `Qwen 2.5 7B` | ~5 GB |
| Phi-4 14B | `Phi-4` | ~9 GB |
| DeepSeek R1 7B | `DeepSeek R1 7B` | ~5 GB |

### Coding

| Model | Hub Search Term | RAM |
|---|---|---|
| Qwen2.5 Coder 7B | `Qwen 2.5 Coder 7B` | ~5 GB |
| Qwen2.5 Coder 14B | `Qwen 2.5 Coder 14B` | ~9 GB |
| DeepSeek Coder 6.7B | `DeepSeek Coder` | ~4 GB |

> Jan also supports importing any GGUF file from Hugging Face by pasting the model ID (e.g. `bartowski/Llama-3.2-3B-Instruct-GGUF`) into the Hub search bar.

---

## Updating Jan

Download the latest version from [jan.ai/download](https://jan.ai/download) and reinstall.

> ⚠️ After updating Jan on an Intel Mac, the code signing fixes in Steps 2 and 3 must be repeated. Run Step 3a to find the new build folder name.

---

## Notes

- Jan must be running with the Local API Server **started** before enabling it in Jurika or any other client.
- The model must be loaded/active in Jan for the API to respond to chat requests.
- Jan's data folder is at `~/Library/Application Support/Jan/data/` — this is where models and conversation history are stored.
- Jan also supports connecting to cloud providers (OpenAI, Anthropic, Google Gemini, Groq, Mistral) via **Settings → Model Providers**. These do not require the local server.
- A Jan CLI (`jan`) is also available as of Jan v0.7.8+ for terminal-based model serving and agent workflows.