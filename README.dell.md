# Local AI Coding Setup — Dell Pro 16 Plus (PB16250)

Hardware: Intel Core Ultra 7, 32 GB RAM, Intel Arc iGPU, Windows.

A private, local "Claude Code style" coding agent.
No cloud, no API keys, no monthly fees.

---

## Read this first — your hardware is different from a Mac

Two things matter on this laptop:

1. **32 GB RAM (not 128).** Big models do not fit. The best realistic model is a
   30B "MoE" model that only activates 3B parameters at a time, so it stays fast
   and small in memory. This is the sweet spot for your machine.

2. **Intel Arc GPU support is not as smooth as Apple's.** On Mac the GPU "just
   works." On Intel + Windows, GPU acceleration works but can break after a
   driver update. So this guide gives you three options, from best to safest:
   - **Option A:** Ollama with Vulkan (uses the Intel Arc GPU). Try this first.
   - **Option B:** LM Studio (more stable GPU support on Intel). Use if A fails.
   - **Option C:** CPU only. Always works, just slower.

You will still get a very usable coding agent. Just expect lower speed than a
high-end Mac.

---

## What you will have at the end

| Tool        | Job                                              |
|-------------|--------------------------------------------------|
| Ollama      | Runs the AI model (on GPU if possible, else CPU) |
| Open WebUI  | Chat with the model in your browser (Docker)     |
| OpenCode    | Claude-Code-style agent in the terminal (Docker) |

Main model: **qwen3-coder:30b** (good for coding, fits in 32 GB).
Backup fast model: **qwen2.5-coder:7b** (small and quick).

---

## Step 0 — Update your Intel GPU driver

Before anything else, install the latest Intel Arc graphics driver from
Intel's official website. Old or broken drivers are the #1 reason GPU
acceleration fails. Restart after installing.

---

## OPTION A — Ollama with Intel Arc GPU (try this first)

### A1. Install Ollama

Download the Windows installer from https://ollama.com and run it.
The Desktop App installs the `ollama` command too.

### A2. Turn on Vulkan (this is what uses the Intel GPU)

Set a Windows environment variable so it stays permanent:

1. Press Start, search **"Edit the system environment variables"**, open it.
2. Click **Environment Variables**.
3. Under **User variables**, click **New**.
4. Name: `OLLAMA_VULKAN`  →  Value: `1`
5. Click OK on all windows.

Also turn on network access so Docker can reach Ollama later. Add another
variable the same way:

- Name: `OLLAMA_HOST`  →  Value: `0.0.0.0:11434`

Then **fully quit Ollama** (system tray icon → Quit) and start it again.

### A3. Check if the GPU is actually used

Pull a small model and run it:

```powershell
ollama pull qwen2.5-coder:7b
ollama run qwen2.5-coder:7b "hi"
```

In a second PowerShell window:

```powershell
ollama ps
```

Look at the `PROCESSOR` column:

- Says **100% GPU** → great, Option A works. Continue to "Step 1".
- Says **100% CPU** → the Arc GPU is not being used. Go to **Option B**.

---

## OPTION B — LM Studio (more stable GPU on Intel)

If Ollama would not use your Arc GPU, use LM Studio instead. It has more
reliable Vulkan support for Intel graphics.

### B1. Install LM Studio

Download from https://lmstudio.ai and install.

### B2. Load a model and enable the GPU

1. In LM Studio, search and download **Qwen2.5 Coder 7B** (start small).
2. Open the model settings (right side).
3. Find the **GPU Offload** slider and move it up so layers go to the Intel GPU.
4. You should see the GPU being used in the performance readout.

### B3. Turn on the local server (so Docker/OpenCode can reach it)

1. Go to the **Local Server** tab (the `</>` icon on the left).
2. Click **Start Server**.
3. Note the address — by default `http://localhost:1234/v1`.

LM Studio gives you an OpenAI-compatible API, so OpenCode can use it.
Later, in the OpenCode config, you point the `baseURL` to LM Studio's address
instead of Ollama's.

---

## OPTION C — CPU only (always works)

If neither GPU path works, just use Ollama on CPU. Everything in this guide
still works; the model is simply slower. No special setup — Ollama falls back
to CPU automatically.

---

## Step 1 — Get the model and set the context window

Pull the main coding model:

```powershell
ollama pull qwen3-coder:30b
```

By default Ollama uses only 4096 tokens of context, which is too small for a
coding agent. On 32 GB, do NOT go to 128k (too much memory). A safe value is
**32k**. Create a file named `Modelfile` (no extension) with this content:

```
FROM qwen3-coder:30b
PARAMETER num_ctx 32768
```

Then build your custom model:

```powershell
ollama create qwen3-coder-32k -f Modelfile
```

You now have **qwen3-coder-32k** with a 32k context window.

> If the 30B model feels too slow on your machine, use the 7B model as your
> daily driver instead and keep the 30B for harder tasks.

---

## Step 2 — Install Docker Desktop (with WSL2)

1. Install WSL2 first. In PowerShell **as Administrator**:

   ```powershell
   wsl --install
   ```

   Restart when asked, then set a Linux username and password.

2. Download and install **Docker Desktop** from https://www.docker.com.
   During setup, keep **"Use WSL 2 based engine"** turned ON.

3. Open Docker Desktop once and let it finish starting.

Note: On Windows, Docker reaches Ollama through `host.docker.internal`, so the
containers can talk to the model running on your host.

---

## Step 3 — Project folder

In PowerShell:

```powershell
mkdir $HOME\opencode-docker\workspace
mkdir $HOME\opencode-docker\opencode-config
cd $HOME\opencode-docker
```

Put the two files below into this folder.

---

## Step 4 — docker-compose.yml

Save as `opencode-docker\docker-compose.yml`:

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

---

## Step 5 — opencode-config/opencode.json

Save as `opencode-docker\opencode-config\opencode.json`.

**If you use Ollama (Option A or C):**

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (Host)",
      "options": {
        "baseURL": "http://host.docker.internal:11434/v1"
      },
      "models": {
        "qwen3-coder-32k": {
          "name": "Qwen3-Coder 30B (32k)"
        }
      }
    }
  }
}
```

**If you use LM Studio (Option B)** instead, use this:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "lmstudio": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "LM Studio (Host)",
      "options": {
        "baseURL": "http://host.docker.internal:1234/v1"
      },
      "models": {
        "qwen2.5-coder-7b": {
          "name": "Qwen2.5 Coder 7B (LM Studio)"
        }
      }
    }
  }
}
```

(Use the exact model name shown in LM Studio's server panel.)

---

## Step 6 — Start everything

```powershell
cd $HOME\opencode-docker
docker compose up -d
docker compose ps
```

---

## Step 7 — Use it

**Chat UI (browser):**

```
http://localhost:3000
```

Create a local account the first time. Your models appear in the dropdown.

**Coding agent (terminal):**

```powershell
docker compose exec opencode bash
```

Then inside the container:

```bash
cd /workspace
opencode
```

In OpenCode type `/models` and pick your model.

Put your projects in `opencode-docker\workspace`. That folder shows up as
`/workspace` inside the container so the agent can edit your files.

---

## Step 8 — Stop or clean up

```powershell
docker compose down        # stop containers
docker compose down -v      # also delete data
```

---

## Tips for this laptop

- Keep one PowerShell window open running Ollama (or LM Studio's server) the
  whole time. The containers need it.
- `ollama ps` being empty just means no model is loaded right now. Normal.
- Watch your RAM. With 32 GB, close heavy apps (browser tabs, IDE) when running
  the 30B model. If things swap to disk, it gets very slow.
- For day-to-day quick edits, the 7B model is much snappier. Switch up to the
  30B only for the harder, multi-file tasks.
- If GPU speed suddenly drops after a Windows update, it is almost always a new
  Intel graphics driver. Roll the driver back or update Ollama/LM Studio.

---

## Honest expectations

This laptop can run a real local coding agent, but it sits well below a
128 GB Mac and far below cloud Claude Code.

- **Speed:** usable, not fast. The Intel Arc iGPU helps when it works, but it is
  not a dedicated GPU. Expect to wait for longer answers.
- **Model size:** capped around the 30B MoE class. The big frontier-class open
  models simply do not fit in 32 GB.
- **Quality:** good for everyday coding, refactoring, tests, and explanations.
  Large complex codebases and long autonomous runs are still much better on
  cloud models.
- **The win:** full privacy, zero token cost, works offline, no lock-in.
```

If you also have a Mac, see `README.m3.md` for the much faster 128 GB setup.
