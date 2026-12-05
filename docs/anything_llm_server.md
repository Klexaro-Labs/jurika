# Setting Up AnythingLLM as a Local AI Server

A guide to setting up AnythingLLM Desktop and connecting it to Jurika.

> **Last verified:** April 2026 — AnythingLLM Desktop  
> **Last updated:** December 2026 

---

## Prerequisites

- macOS, Windows, or Linux
- [AnythingLLM Desktop](https://anythingllm.com/download) installed

---

## Step 1: Install AnythingLLM

Download the desktop app from [anythingllm.com/download](https://anythingllm.com/download) and install it for your platform. No additional dependencies required.

---

## Step 2: Download a Model

When you first open AnythingLLM, it walks you through onboarding:

1. Click **Get Started**
2. On the LLM Preference screen, select **AnythingLLM Default (Built-in)**
3. AnythingLLM will automatically download a default model for you
4. Wait for the download to complete — progress shows in the top-right of the app

> You can also use cloud providers (OpenAI, Anthropic, Groq etc.) or connect external local providers (Ollama, LM Studio) via **Settings → AI Providers → LLM** at any time.

---

## Step 3: Create a Workspace

Workspaces are AnythingLLM's chat environments. Each workspace has its own LLM settings, system prompt, and documents.

1. Click **+ New Workspace** in the left sidebar
2. Give it a name (e.g. `myworkspace`)
3. Optionally configure:
   - **System Prompt** — custom instructions for the LLM
   - **Agent Configuration** — set an agent LLM provider for `@agent` mode
4. Click **Save**

> The workspace slug (URL-safe name) is what Jurika uses — e.g. `myworkspace` → `/api/v1/workspace/myworkspace/chat`

---

## Step 4: Get Your API Key

1. Go to **Settings → Tools → Developer API**
2. Generate an API key
3. Copy it — you'll need it in Jurika

> The API runs at `http://localhost:3001` by default.

### Verify the API is working

```bash
curl http://localhost:3001/api/workspaces \
  -H "Authorization: Bearer YOUR_API_KEY"
```

Expected response:

```json
{
  "workspaces": [
    {
      "id": 1,
      "name": "myworkspace",
      "slug": "myworkspace",
      "chatMode": "automatic"
    }
  ]
}
```

---

## Step 5: Connect Jurika

Once AnythingLLM is running with at least one workspace, Jurika detects it automatically.

| Setting | Value |
|---|---|
| Base URL | `http://localhost:3001` |
| Workspaces endpoint | `http://localhost:3001/api/workspaces` |
| Chat endpoint | `http://localhost:3001/api/v1/workspace/{slug}/chat` |
| API Key | From Settings → Developer API |

In Jurika:
1. Go to **Local AI Agents → AnythingLLM**
2. Select **Enable**
3. Enter your API key
4. Workspaces load automatically

---

## Step 6: Chat and Agent Mode

### Normal Chat
Type your message normally. AnythingLLM responds using the configured LLM and any documents uploaded to the workspace.

### Agent Mode
Enable **Agent Mode** in Jurika's AnythingLLM settings. All messages will automatically be prefixed with `@agent`, triggering agent capabilities:

- Web search
- Document summarization
- RAG (retrieval-augmented generation)
- File system access (if enabled in Settings → Agent Skills)
- SQL connector (if enabled)

You can also type `@agent` manually at the start of any message without enabling Agent Mode.

To exit agent mode mid-conversation, type `/exit`.

> Agent mode takes longer to respond — it's doing web searches and tool calls. Jurika automatically uses a 10-minute timeout for agent mode.

---

## Troubleshooting

### `Connection refused` on `http://localhost:3001`
AnythingLLM is not running. Open the desktop app.

### `401 Unauthorized`
Invalid or missing API key. Regenerate it in **Settings → Developer API**.

### `Message is empty` error
The workspace slug may be incorrect. Verify via the API workspaces endpoint.

### Agent times out
Agent mode does web searches and tool calls — this takes longer than normal chat. If it times out, try a simpler query first.

### No workspaces found
Create at least one workspace in AnythingLLM before connecting Jurika.

---

## Notes

- AnythingLLM must be running before enabling it in Jurika.
- Workspaces reload automatically when you reconnect.
- Documents uploaded to a workspace are available for RAG queries from Jurika.
- AnythingLLM also supports MCP servers, custom agent skills, and agent flows for advanced workflows.