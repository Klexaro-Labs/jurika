# Setting Up Open WebUI as a Local AI Server

A guide to setting up Open WebUI via Docker and connecting it to Jurika.

> **Last verified:** April 2026 — Open WebUI v0.9.2  
> **Last updated:** December 2026 

---

## Prerequisites

- macOS, Windows, or Linux
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running

---

## Step 1: Install Docker Desktop

Download and install Docker Desktop from [docker.com](https://www.docker.com/products/docker-desktop/). Once installed, open it and wait for the whale icon in the menu bar to stop animating — this means Docker is running.

---

## Step 2: Run Open WebUI

Open a terminal and run the following command:

```bash
docker run -d \
  -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```

Flag breakdown:

| Flag | Purpose |
|---|---|
| `-p 3000:8080` | Exposes Open WebUI on `http://localhost:3000` |
| `--add-host=host.docker.internal:host-gateway` | Allows Open WebUI to reach Ollama or other local services running on your host machine |
| `-v open-webui:/app/backend/data` | Persists your data (models, chats, settings) across container restarts |
| `--restart always` | Auto-starts the container on system reboot |

Docker will pull the image on first run — this may take a few minutes.

### Verify it's running

```bash
curl http://localhost:3000
```

If you get an HTML response, Open WebUI is up. If you get `Connection refused`, wait 30–60 seconds and try again — the container is still starting.

---

## Step 3: Create an Account

1. Open `http://localhost:3000` in your browser
2. Sign up with any email and password — this is local only
3. The first account created is automatically an admin

---

## Step 4: Connect a Model Provider

Open WebUI automatically detects Ollama if it's running on your machine — no configuration needed. Your Ollama models will appear in the model selector at the top of the chat.

> If you don't have Ollama, you can connect other providers via **Admin Panel → Settings → Connections**.

---

## Step 5: Enable API Keys

By default, API key access is disabled. Enable it as admin:

1. Click your profile icon (top right) → **Admin Panel**
2. Go to **Settings → General**
3. Scroll to **Authentication** and toggle **Enable API Keys** on
4. Click **Save**

---

## Step 6: Generate Your API Key

1. Click your profile icon → **Settings**
2. Go to **Account** in the left sidebar
3. Scroll to **API Keys** → click **+ Create new secret key**
4. Copy the key — it starts with `sk-...`

> You cannot view the key again after closing the dialog. Copy it now.

### Verify the API is working

```bash
curl -H "Authorization: Bearer YOUR_API_KEY" http://localhost:3000/api/models
```

Expected response:

```json
{
  "data": [
    {
      "id": "llama3.2:latest",
      "name": "llama3.2:latest",
      "object": "model",
      "owned_by": "ollama"
    }
  ]
}
```

---

## Step 7: Connect Jurika

Once Open WebUI is running with at least one model available, connect it in Jurika.

| Setting | Value |
|---|---|
| Base URL | `http://localhost:3000` |
| Models endpoint | `GET http://localhost:3000/api/models` |
| Chat endpoint | `POST http://localhost:3000/api/chat/completions` |
| API Key | From Settings → Account → API Keys |

In Jurika:
1. Go to **Local AI Agents → Open WebUI**
2. Select **Enable**
3. Select **Edit** and enter your API key
4. Select **Save** — models load automatically

---

## Step 8: Chat Mode

Open WebUI exposes all connected models via its OpenAI-compatible API. Once connected, you can chat with any model available in your Open WebUI instance — including Ollama models, OpenAI models, and any other configured providers.

---

## Troubleshooting

### `Connection refused` on `http://localhost:3000`
Docker Desktop is not running, or the container hasn't started yet. Open Docker Desktop and wait for it to fully start, then try again.

### `401 Not authenticated`
Your API key is missing or incorrect. Regenerate it in **Settings → Account → API Keys** and re-enter it in Jurika's Edit dialog.

### `No models found`
Open WebUI has no model provider connected. Make sure Ollama is running on your machine, or connect a cloud provider via **Admin Panel → Settings → Connections**.

### Container stops after reboot
The `--restart always` flag should handle this automatically. If not, run `docker start open-webui` manually, or check Docker Desktop → Containers.

### Models from Ollama not showing
Open WebUI connects to Ollama via `host.docker.internal:11434`. Make sure Ollama is running (`ollama serve`) before starting Open WebUI.

---

## Notes

- Open WebUI must be running (Docker container active) before enabling it in Jurika.
- All models configured in Open WebUI are available — including Ollama, OpenAI, and custom providers.
- Open WebUI also supports RAG, web search, image generation, and agent pipelines for advanced workflows.
- Data persists in the `open-webui` Docker volume — your chats and settings survive container restarts and updates.