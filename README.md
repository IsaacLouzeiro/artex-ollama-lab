# ARTEX + Ollama on an RTX 3060 — CTF Lab Guide

**English** · [Português](README.pt-br.md)

A step-by-step guide to running [ARTEX](https://github.com/BaaRai/ARTEX) (an LLM-driven, self-hosted pentest platform) with a local model on a single **NVIDIA RTX 3060 (12 GB)**, for use in your own authorized lab or CTF.

ARTEX is an agent, not a scanner. A *planner* breaks your goal into intents, *workers* run real tools (nmap, nikto, sqlmap, ffuf) against the target, and every finding is tied to the HTTP request/response that proves it. This guide wires it to a local model served by Ollama, and also shows how to swap the "brain" for a cheap cloud model (DeepSeek) when the local one isn't enough for planning.

> Prefer a narrative version of the story behind this setup? There's a companion blog post about going from Ollama to DeepSeek.

## Requirements

| Requirement | Detail |
|---|---|
| GPU | NVIDIA ~12 GB VRAM (RTX 3060) + working driver |
| OS | Linux, or Windows with WSL2 (Ubuntu) |
| Software | Docker + Compose v2, Ollama, PostgreSQL (comes up inside Compose) |
| LLM | Local Ollama, or Anthropic / DeepSeek (OpenAI-compatible) |

> If you already built the PentAGI lab, Ollama and the `pentagi-qwen14` model are ready. Skip to Step 3.

## Step 1: Prerequisites

**1. GPU is recognized:**

```bash
nvidia-smi
```

**2. Docker + Compose** (skip if you already have them; Ubuntu/WSL2):

```bash
sudo apt update && sudo apt install -y docker.io docker-compose-v2
sudo usermod -aG docker $USER   # log out and back in afterwards
```

**3. Ollama:**

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

If the installer complains about `zstd`, run `sudo apt-get install -y zstd` and try again.

## Step 2: The model in Ollama, with tool calling and 16k context

ARTEX only works if the model returns tool calls in a **structured** `tool_calls` block. Many popular models fake it: they write "I'll use tool X" in plain text and never dispatch anything. `qwen2.5-coder` does this. **Qwen3** emits real `tool_calls`.

**1. Expose Ollama on the network** (otherwise the ARTEX container can't reach it):

```bash
sudo mkdir -p /etc/systemd/system/ollama.service.d
sudo tee /etc/systemd/system/ollama.service.d/override.conf > /dev/null << 'EOF'
[Service]
Environment="OLLAMA_HOST=0.0.0.0"
Environment="OLLAMA_FLASH_ATTENTION=1"
Environment="OLLAMA_KV_CACHE_TYPE=q8_0"
EOF
sudo systemctl daemon-reload && sudo systemctl restart ollama
```

Confirm the bind (should show `0.0.0.0:11434`):

```bash
sudo ss -tlnp | grep 11434
```

**2. Pull a model with tool calling and create the 16k profile:**

```bash
ollama pull qwen3:14b
cat > ~/Modelfile.pentagi << 'EOF'
FROM qwen3:14b
PARAMETER num_ctx 16384
PARAMETER temperature 0.2
EOF
ollama create pentagi-qwen14 -f ~/Modelfile.pentagi
```

`qwen3:14b` fits in 12 GB and has a built-in reasoning mode that helps planning. For more speed and context headroom, `qwen3:8b` does almost the same.

**3. Validate tool calling.** ARTEX won't run without structured `tool_calls`:

```bash
curl -s http://localhost:11434/api/chat -d '{
  "model": "pentagi-qwen14",
  "messages": [{"role":"user","content":"What is the weather in Paris? Use the get_weather tool."}],
  "tools": [{"type":"function","function":{"name":"get_weather","description":"Get weather","parameters":{"type":"object","properties":{"city":{"type":"string"}},"required":["city"]}}}],
  "stream": false
}' | python3 -m json.tool
```

The response must contain a `"tool_calls": [...]` block (with empty `content`). Avoid `qwen2.5-coder` and `qwen2.5` in general: they bury the call in text and fail in ARTEX.

## Step 3: Install ARTEX

**1. Clone and prepare `.env`:**

```bash
cd ~ && git clone https://github.com/BaaRai/ARTEX && cd ARTEX
cp .env.example .env
```

**2. Generate the required secrets** (Compose refuses to start without them):

```bash
sed -i 's|^POSTGRES_PASSWORD=.*|POSTGRES_PASSWORD='"$(openssl rand -hex 16)"'|' .env
for v in ARTEX_RUNNER_TOKEN ARTEX_SECRET_KEY; do
  val=$(openssl rand -hex 32)
  grep -q "^$v=" .env && sed -i "s|^$v=.*|$v=$val|" .env || echo "$v=$val" >> .env
done
```

**3. Point the LLM at your Ollama and allow the private host.** Edit `.env` (`nano .env`) and set/add:

```env
ARTEX_LLM_PROVIDER=ollama
ARTEX_LLM_MODEL=pentagi-qwen14
ARTEX_LLM_BASE_URL=http://host.docker.internal:11434
ARTEX_LLM_PRIVATE_ENDPOINTS=host.docker.internal:11434
```

> **Why `ARTEX_LLM_PRIVATE_ENDPOINTS`:** for security (anti-SSRF), ARTEX blocks LLM endpoints that resolve to a private IP. `host.docker.internal` resolves to the gateway (a private IP), so it's only accepted if it's in this allowlist. The value must be exactly the host:port of the Base URL.

**4. WSL2 with native Docker:** enable `host.docker.internal` via a Compose override:

```bash
cat > ~/ARTEX/docker-compose.override.yml << 'EOF'
services:
  artex:
    extra_hosts:
      - "host.docker.internal:host-gateway"
EOF
```

Confirm the main service name in `docker-compose.yml`; if it isn't `artex`, adjust.

## Step 4: Equip the worker with Kali, build and run

ARTEX has two images. The **panel** carries the tools but doesn't execute in the sandbox; the **worker** is what runs the commands. The default worker is a minimal Debian (only nmap, curl, python), not Kali. Swap its base for Kali, or the agent gets "tool not found" on nikto, sqlmap, ffuf and nuclei.

**1. Equip the worker with Kali.** Replace `Dockerfile.worker`:

```bash
cd ~/ARTEX
cp Dockerfile.worker Dockerfile.worker.bak
cat > Dockerfile.worker << 'DOCKEREOF'
FROM --platform=$BUILDPLATFORM golang:1.26.11-bookworm AS wrap-build
WORKDIR /src
COPY go.mod go.sum ./
COPY cmd/artex-exec-wrap/ ./cmd/artex-exec-wrap/
ARG TARGETOS=linux
ARG TARGETARCH
RUN CGO_ENABLED=0 GOOS=${TARGETOS} GOARCH=${TARGETARCH} go build -trimpath -ldflags="-s -w" -o /out/artex-exec-wrap ./cmd/artex-exec-wrap

FROM kalilinux/kali-rolling
RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
      bash ca-certificates curl dnsutils git iputils-ping jq netcat-openbsd \
      nmap python3 procps \
      nikto dirb gobuster ffuf wfuzz whatweb sqlmap nuclei seclists; \
    rm -rf /var/lib/apt/lists/*; \
    groupadd -g 10001 exec; \
    useradd -u 10001 -g 10001 -d /home/exec -m -s /bin/bash exec; \
    mkdir -p /workspace /home/exec; \
    chown -R 10001:10001 /workspace /home/exec
RUN mkdir -p /opt/nuclei-templates && HOME=/opt nuclei -update-templates -disable-update-check || true; \
    chown -R 10001:10001 /opt/nuclei-templates || true
RUN find / -xdev -perm /6000 -type f -exec chmod a-s {} +

COPY --from=wrap-build /out/artex-exec-wrap /usr/local/bin/artex-exec-wrap
RUN chmod 0755 /usr/local/bin/artex-exec-wrap

USER 10001:10001
WORKDIR /workspace
ENV HOME=/home/exec LANG=C.UTF-8 TERM=xterm
CMD ["sleep", "infinity"]
DOCKEREOF
```

**2. Build all images.** This includes the worker and the egress-proxy. The egress-proxy is created dynamically, and if you don't build it first, the task fails with `sandbox runner unavailable`:

```bash
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
```

**3. Bring the stack up:**

```bash
docker compose up -d
```

**4. First access.** Get the token and open the UI:

```bash
docker compose logs artex | grep "Setup token"
```

Open `http://localhost:8787` and enter the token on the `/setup` screen.

Confirm the worker is Kali and equipped:

```bash
docker run --rm --entrypoint sh artex-worker:local -c 'grep PRETTY /etc/os-release; for t in nmap nikto sqlmap ffuf gobuster nuclei; do command -v $t >/dev/null && echo "OK $t" || echo "-- $t"; done'
```

It should show `Kali GNU/Linux` and all `OK`. Wordlists live in `/usr/share/seclists` and `/usr/share/wordlists`.

## Step 5: Configure the LLM (and why you may want Claude or DeepSeek on the planner)

`.env` sets the default, but ARTEX wants the profile registered in the UI. Go to **System → LLM → + Create**:

| Field | Value |
|---|---|
| Name | `ollama-local` |
| Format | **Ollama (local, no key needed)** |
| Model | `pentagi-qwen14` |
| Base URL | `http://host.docker.internal:11434` (no `/v1`) |
| API Key | empty |

Click **Test connection** → **Healthy** → mark it **Active** (star).

> If you get **"endpoint URL host is not allowed"**, that's the anti-SSRF guard blocking a private IP. Confirm `ARTEX_LLM_PRIVATE_ENDPOINTS=host.docker.internal:11434` in `.env` and `docker compose up -d`. If you get **"failed to resolve host"**, the `extra_hosts` entry is missing (Step 3).

**The local 14B stalls the planner.** On multi-goal objectives the local model trips on `planning made no dispatchable progress`. It's a capacity limit, not a config bug: a 14B can execute a command but struggles to orchestrate a multi-phase plan. Two ways out, both as an **Active** profile:

**Option A — DeepSeek Flash (the cheap one, recommended).** Structured tool calling, good reasoning, and it costs cents per million tokens. OpenAI-compatible API:

| Field | Value |
|---|---|
| Format | **OpenAI** |
| Model | `deepseek-flash` |
| Base URL | `https://api.deepseek.com` (if you get a 404, try `/v1`) |
| API Key | your `sk-...` key from platform.deepseek.com |

Use the name `deepseek-flash`, which currently points to V4.1 Flash. The form `deepseek/deepseek-v4.1-flash` is only for gateways like OpenRouter. No need to touch `ARTEX_LLM_PRIVATE_ENDPOINTS` (that's only for the local Ollama), and the LLM call leaves from the panel, so it doesn't hit the target's egress scope.

**Option B — Claude (top reasoning, higher cost).**

| Field | Value |
|---|---|
| Format | **Anthropic** |
| Model | `claude-sonnet-5-5` |
| Base URL | `https://api.anthropic.com` (no `/v1`) |
| API Key | your `sk-ant-...` key (from console.anthropic.com) |

The active profile is shared by all agents, so the cloud model plans **and** executes. Keep the local one for small, mechanical tasks.

## Step 6: Target and scope approval (egress)

By default ARTEX doesn't let the sandbox talk to the internet. Each task has an egress proxy that only allows the domains in the **approved scope**. That's how the test stays contained on the right target, and also how it captures the traffic that proves each finding.

**External target (public host).** No network to connect; the target is reachable over the internet. Confirm ARTEX can reach it:

```bash
docker run --rm --network artex_default curlimages/curl -s -o /dev/null -w "%{http_code}\n" -m 10 http://YOUR-TARGET/
```

A `200`/`302` confirms it. A `000` from inside `artex_runner-net` is expected: that network is isolated, and real egress goes through the proxy after approval.

**Local target** (your own container, e.g. DVWA): bring it up without exposing ports and make it reachable on the ARTEX network. Access still goes through scope approval.

**Approve the scope.** This is the gate that opens egress. In the task, under **Task Scope**, add the host or domain as a **Root domain** and make sure it's **enforced** (not "coverage/Agent"). Without it you get `egress denied: domain ... is not in task scope`. It's an operator approval, once per target, and it works as deny-by-default.

**Turn on traffic capture** in the **Traffic** tab. Proven findings depend on it.

## Step 7: Start the test

Pre-check: **active model** (Step 5), **approved scope** (Step 6), and **capture on**.

In **Tasks → new task**, start focused: one phase per task. Too big an objective overflows the context and stalls the planner. A recon example:

> Authorized target: host `YOUR-TARGET`, port 80 (HTTP). Recon only: `nmap -sV -Pn YOUR-TARGET`, technologies with `whatweb`/`httpx`, headers and revealing files. Do not exploit yet.

Follow along in **Tool Execution** (commands), **Findings**, and **Traffic** (evidence). For fuzzing, point at the Kali wordlists, e.g. `/usr/share/seclists/Discovery/Web-Content/common.txt`.

While it runs, check the GPU (if using the local model):

```bash
ollama ps
```

## Verification & troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Flow stalls: `planning made no dispatchable progress` | Local 14B can't drive the planner | Use DeepSeek (`deepseek-flash`) or Claude (`claude-sonnet-5-5`) as the active profile (Step 5) |
| `sandbox runner unavailable` / `No such image: artex-egress-proxy:local` | Egress-proxy image not built | `docker compose --profile build-only build artex-worker artex-egress-proxy` (Step 4) |
| Tools "not available" (nikto/sqlmap/ffuf…) | Worker is minimal Debian, not Kali | Swap `Dockerfile.worker` to a Kali base and rebuild (Step 4) |
| `egress denied: domain ... not in task scope` | Scope not approved/enforced | Approve the target in **Task Scope** as Root domain, enforced (Step 6) |
| LLM Test: `endpoint URL host is not allowed` | Anti-SSRF guard blocks private IP | `ARTEX_LLM_PRIVATE_ENDPOINTS=host.docker.internal:11434` + `docker compose up -d` |
| LLM Test: `failed to resolve host` | `host.docker.internal` doesn't resolve (WSL2) | `extra_hosts: host.docker.internal:host-gateway` in the override (Step 3) |
| Compose won't start: `required variable X missing` | Empty secret (`ARTEX_RUNNER_TOKEN`, etc.) | Generate with `openssl rand -hex 32` in `.env` |
| External target returns `000` only from inside `runner-net` | Runner network is isolated by design | Normal; real egress goes through the proxy after scope approval |

Stack logs:

```bash
docker compose logs -f artex
```

## `ARTEX_SANDBOX=off` mode (nmap and raw networking)

By default the worker is isolated and egress goes through an HTTP/SOCKS proxy, so **nmap and raw-network tools don't work** (nmap does DNS and TCP directly, ignores the proxy, and returns `Temporary failure in name resolution`). To run nmap inside ARTEX, only with `ARTEX_SANDBOX=off`, which runs commands directly on the panel with normal networking.

**Equip the panel with the Kali toolset (needed for `off`).** In `off` mode the tools run on the **panel** (the `artex` container), which is Debian by default and lacks nikto, gobuster, dirb and whatweb. When one is missing, ARTEX returns `missing_executable`. The fix is to swap the panel base for Kali in a derived image that copies the original app (`/app`) on top of Kali with the full toolset:

```bash
cd ~/ARTEX
cat > Dockerfile.panel-tools << 'EOF'
FROM artex:local AS app
FROM kalilinux/kali-rolling
RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
      bash ca-certificates curl git python3 openssl procps \
      nmap nikto dirb gobuster ffuf wfuzz whatweb sqlmap nuclei seclists; \
    rm -rf /var/lib/apt/lists/*; \
    groupadd --gid 10001 artex-exec; \
    useradd --uid 10001 --gid 10001 -m -s /bin/bash artex-exec
COPY --from=app /app /app
RUN chmod +x /app/artex /app/start.sh 2>/dev/null || true
WORKDIR /app
CMD ["/app/start.sh", "-addr", ":8787", "-proxy", ":8788"]
EOF
docker build -t artex-fulltools:local - < Dockerfile.panel-tools
```

> **The `CMD` line is what breaks most often.** The Kali image uses `bash` as its default command. Without the `CMD` pointing at `start.sh`, the container starts, runs `bash`, exits with code 0, and sits in `Restarting (0)` — and the UI returns `ERR_CONNECTION_REFUSED`. The build goes through stdin (`- < Dockerfile`) so the `keys` folder (root-restricted) isn't sent in the context.

Point the panel at that image in the override and bring it up:

```bash
cat > ~/ARTEX/docker-compose.override.yml << 'EOF'
services:
  artex:
    image: artex-fulltools:local
    extra_hosts:
      - "host.docker.internal:host-gateway"
EOF
docker compose up -d
```

Confirm the panel is **`Up`** (COMMAND column = `start.sh`, not `bash`) and that it sees the tools:

```bash
docker compose ps
docker compose exec artex sh -c 'grep PRETTY /etc/os-release; for t in nmap nikto dirb gobuster ffuf wfuzz whatweb sqlmap nuclei; do command -v $t >/dev/null && echo "OK $t" || echo "-- $t"; done'
```

It should show **Kali GNU/Linux Rolling** and all `OK`, and `localhost:8787` opens. Kali wordlists live in `/usr/share/wordlists/` (e.g. `dirb/common.txt`, `dirb/big.txt`, `seclists/`); `dirb/medium.txt` does not exist by default. To roll back to the Debian panel, remove the `image:` line from the override and run `docker compose up -d`.

**Limit network egress.** You can restrict egress at the host firewall to the domains you're testing, even without the per-task proxy:

```bash
cd ~/ARTEX
echo "target.yourlab.example" >> egress-guard/lists/scope-domains.txt
EGRESS_MODE=enforce docker compose -f docker-compose.yml -f docker-compose.egress.yml up -d
docker compose logs egress-guard | tail
```

This doesn't fix `planning stalled` (that's the 14B planner limit). For that, use atomic tasks (one command per task) or DeepSeek/Claude as the active profile. A couple of notes: switch back to `ARTEX_SANDBOX=required` when you don't need nmap/raw networking, and running nmap outside ARTEX (directly on Kali/WSL) doesn't touch the container.

## Cleanup

```bash
# Remove the training target
docker rm -f alvo-dvwa

# Stop the ARTEX stack (from ~/ARTEX)
docker compose down
```

To also drop the volumes (ARTEX database and data), use `docker compose down -v`. It's irreversible: it wipes users, findings and captured traffic.

## Use only against authorized targets

Run this only against systems you own or are explicitly authorized to test (your own lab, DVWA/Juice Shop, or a sanctioned CTF). Unauthorized testing is illegal in most jurisdictions.

## License

MIT — see [LICENSE](LICENSE).
