# Local AI Coding Setup — MacBook Pro M3 (128 GB)

A private, local "Claude Code style" coding agent.
No cloud, no API keys, no monthly fees.

This setup runs the AI model **natively on the Mac** (so it uses the Metal GPU)
and runs the **chat UI and the coding agent in Docker**.

---

## Important: GPU and Docker on Mac

On a Mac, Docker **cannot** use the Apple GPU inside a container.
If you put the AI model inside Docker, it runs on the slow CPU.

So we do this instead:

- **Ollama runs on the Mac directly** → uses the fast Metal GPU.
- **Open WebUI and OpenCode run in Docker** → they only talk to Ollama.

This way you keep the speed and still get a clean Docker setup.

---

## What you will have at the end

| Tool        | Where it runs   | What it does                          |
|-------------|-----------------|---------------------------------------|
| Ollama      | Mac (native)    | Runs the AI model on the GPU          |
| Open WebUI  | Docker          | Chat with the model in your browser   |
| OpenCode    | Docker          | Claude-Code-style agent in terminal   |

Main model: **qwen3-coder:30b** (fast, good for coding, ~36 tokens/sec on M3).

---

## Step 1 — Ollama (Desktop App)

You already installed the Ollama Desktop App. Good. Do **not** install it again.

You only need to let Docker reach it over the network.

**Option A — easiest (use this if your app has it):**
Click the Ollama icon in the menu bar → **Settings** →
turn on **"Expose Ollama to the network"**.
Then quit and reopen the app.

**Option B — if the app has no such switch:**
Run this in the terminal:

```bash
launchctl setenv OLLAMA_HOST "0.0.0.0:11434"
launchctl setenv OLLAMA_FLASH_ATTENTION "1"
launchctl setenv OLLAMA_KV_CACHE_TYPE "q8_0"
launchctl setenv OLLAMA_MAX_LOADED_MODELS "2"
```

Then **quit Ollama from the menu bar and open it again**.
(Note: `launchctl` settings are lost after a Mac restart. Re-run them if needed,
or use Option A, which is saved permanently.)

**Check it works:**

```bash
curl http://localhost:11434/api/tags
```

This should return a list (JSON). If it does, you are ready.

---

## Step 2 — Get the model and set a big context window

Download the model:

```bash
ollama pull qwen3-coder:30b
```

By default Ollama uses only 4096 tokens of context. That is too small for a
coding agent. With 128 GB RAM you can go big. Create a file called `Modelfile`:

```bash
cat > Modelfile << 'EOF'
FROM qwen3-coder:30b
PARAMETER num_ctx 131072
EOF

ollama create qwen3-coder-128k -f Modelfile
```

Now you have a model called **qwen3-coder-128k** with a 128k context window.

**Check the GPU is used:**

```bash
ollama run qwen3-coder:30b "hi"
```

While that runs, open a second terminal tab:

```bash
ollama ps
```

Look at the `PROCESSOR` column. It should say **100% GPU**.
(An empty `ollama ps` just means no model is loaded right now — that is normal.)

---

## Step 3 — Install Docker

```bash
brew install --cask docker
open -a Docker
```

Open the app once and accept the license.

---

## Step 4 — Project folder

```bash
mkdir -p ~/opencode-docker/workspace
mkdir -p ~/opencode-docker/opencode-config
cd ~/opencode-docker
```

Put the two config files below into this folder.
(The folder name does not matter. Any name is fine.)

---

## Step 5 — docker-compose.yml

Save this as `~/opencode-docker/docker-compose.yml`:

```yaml
services:
  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    ports:
      - "3000:8080"
    environment:
      - OLLAMA_BASE_URL=http://host.docker.internal:11434
      - WEBUI_AUTH=true
    volumes:
      - open-webui-data:/app/backend/data
    extra_hosts:
      - "host.docker.internal:host-gateway"
    restart: unless-stopped

  opencode:
    image: node:24-slim
    container_name: opencode
    working_dir: /workspace
    stdin_open: true
    tty: true
    command: >
      bash -c "npm install -g opencode-ai >/dev/null 2>&1 && exec bash"
    environment:
      - OLLAMA_BASE_URL=http://host.docker.internal:11434
    volumes:
      - ./workspace:/workspace
      - ./opencode-config:/root/.config/opencode
    extra_hosts:
      - "host.docker.internal:host-gateway"
    restart: unless-stopped

volumes:
  open-webui-data:
```

`host.docker.internal` is how the containers reach Ollama on your Mac.

---

## Step 6 — opencode-config/opencode.json

Save this as `~/opencode-docker/opencode-config/opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (Host, Metal GPU)",
      "options": {
        "baseURL": "http://host.docker.internal:11434/v1"
      },
      "models": {
        "qwen3-coder-128k": {
          "name": "Qwen3-Coder 30B (128k)"
        }
      }
    }
  }
}
```

---

## Step 7 — Start everything

```bash
cd ~/opencode-docker
docker compose up -d
```

Check both containers are running:

```bash
docker compose ps
```

---

## Step 8 — Use it

**Chat UI (browser):**

```
http://localhost:3000
```

Create a local account the first time. Your Ollama models show up
in the model dropdown automatically.

**Coding agent (terminal):**

```bash
docker compose exec opencode bash
# inside the container:
cd /workspace
opencode
```

Inside OpenCode, type `/models` and pick **qwen3-coder-128k**.

Put your code projects in `~/opencode-docker/workspace`.
That folder appears as `/workspace` inside the container, so the agent
can read and edit your files there.

---

## Step 9 — Stop or clean up

```bash
docker compose down        # stop containers
docker compose down -v      # also delete data (WebUI history is removed)
```

---

## Tips

- Keep your projects in `~/opencode-docker/workspace`, not somewhere outside.
- Use **qwen3-coder-128k** as your daily model. It is fast and good for coding.
- For very hard tasks you can later add a bigger model (for example GLM-4.7-Flash
  via MLX). Ask if you want that as a second step.
- `ollama ps` being empty is normal. It only shows models loaded right now.

---

## Honest expectations

This is close to the best a laptop can do in 2026. But it is not Claude Code.

- **Speed:** about 36 tokens/sec with the 30B model. Smooth for daily use.
- **Quality:** very good for most coding, but big complex production codebases
  and long autonomous runs are still better on cloud models like Claude.
- **The win:** full privacy, zero token cost, works offline, no provider lock-in.
