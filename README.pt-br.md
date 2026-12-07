# ARTEX + Ollama na RTX 3060 — Guia de Lab CTF

[English](README.md) · **Português**

Um passo a passo pra rodar o [ARTEX](https://github.com/BaaRai/ARTEX) (uma plataforma de pentest self-hosted dirigida por LLM) com um modelo local numa única **NVIDIA RTX 3060 (12 GB)**, pro seu lab autorizado ou CTF.

O ARTEX é um agente, não um scanner. Um *planner* quebra o objetivo em intents, os *workers* rodam ferramenta de verdade (nmap, nikto, sqlmap, ffuf) contra o alvo, e cada achado fica amarrado à requisição e resposta HTTP que o provam. Este guia liga ele a um modelo local no Ollama, e mostra como trocar o "cérebro" por um modelo de nuvem barato (DeepSeek) quando o local não dá conta de planejar.

## Requisitos

| Requisito | Detalhe |
|---|---|
| GPU | NVIDIA ~12 GB VRAM (RTX 3060) + driver ativo |
| SO | Linux, ou Windows com WSL2 (Ubuntu) |
| Software | Docker + Compose v2, Ollama, PostgreSQL (sobe junto no Compose) |
| LLM | Ollama local, ou Anthropic / DeepSeek (compatível com OpenAI) |

> Se você já montou o lab do PentAGI, o Ollama e o `pentagi-qwen14` já estão prontos. Pule pra Etapa 3.

## Etapa 1: pré-requisitos

**1. GPU reconhecida:**

```bash
nvidia-smi
```

**2. Docker + Compose** (pule se já tiver; Ubuntu/WSL2):

```bash
sudo apt update && sudo apt install -y docker.io docker-compose-v2
sudo usermod -aG docker $USER   # relogue depois
```

**3. Ollama:**

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Se o instalador reclamar de `zstd`, rode `sudo apt-get install -y zstd` e tente de novo.

## Etapa 2: o modelo no Ollama, com tool calling e 16k de contexto

O ARTEX só funciona se o modelo devolver a chamada de ferramenta de forma **estruturada**, num bloco `tool_calls`. Vários modelos famosos fingem: escrevem "vou usar a ferramenta X" no meio do texto e não disparam nada. O `qwen2.5-coder` faz isso. O **Qwen3** emite `tool_calls` de verdade.

**1. Exponha o Ollama na rede** (senão o container do ARTEX não alcança):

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

Confirme o bind (tem que mostrar `0.0.0.0:11434`):

```bash
sudo ss -tlnp | grep 11434
```

**2. Baixe um modelo com tool calling e crie o perfil de 16k:**

```bash
ollama pull qwen3:14b
cat > ~/Modelfile.pentagi << 'EOF'
FROM qwen3:14b
PARAMETER num_ctx 16384
PARAMETER temperature 0.2
EOF
ollama create pentagi-qwen14 -f ~/Modelfile.pentagi
```

O `qwen3:14b` cabe nos 12 GB e tem modo de raciocínio embutido, que ajuda no planejamento. Pra mais velocidade e folga de contexto, o `qwen3:8b` faz quase a mesma coisa.

**3. Valide o tool calling.** O ARTEX não roda sem `tool_calls` estruturado:

```bash
curl -s http://localhost:11434/api/chat -d '{
  "model": "pentagi-qwen14",
  "messages": [{"role":"user","content":"Qual o clima em Paris? Use a ferramenta get_weather."}],
  "tools": [{"type":"function","function":{"name":"get_weather","description":"Get weather","parameters":{"type":"object","properties":{"city":{"type":"string"}},"required":["city"]}}}],
  "stream": false
}' | python3 -m json.tool
```

A resposta precisa trazer um bloco `"tool_calls": [...]` (com `content` vazio). Fuja do `qwen2.5-coder` e do `qwen2.5` em geral: eles enterram a chamada no texto e falham no ARTEX.

## Etapa 3: instalar o ARTEX

**1. Clone e prepare o `.env`:**

```bash
cd ~ && git clone https://github.com/BaaRai/ARTEX && cd ARTEX
cp .env.example .env
```

**2. Gere os segredos obrigatórios** (o Compose recusa subir sem eles):

```bash
sed -i 's|^POSTGRES_PASSWORD=.*|POSTGRES_PASSWORD='"$(openssl rand -hex 16)"'|' .env
for v in ARTEX_RUNNER_TOKEN ARTEX_SECRET_KEY; do
  val=$(openssl rand -hex 32)
  grep -q "^$v=" .env && sed -i "s|^$v=.*|$v=$val|" .env || echo "$v=$val" >> .env
done
```

**3. Aponte o LLM pro seu Ollama e libere o host privado.** Abra o `.env` (`nano .env`) e ajuste/acrescente:

```env
ARTEX_LLM_PROVIDER=ollama
ARTEX_LLM_MODEL=pentagi-qwen14
ARTEX_LLM_BASE_URL=http://host.docker.internal:11434
ARTEX_LLM_PRIVATE_ENDPOINTS=host.docker.internal:11434
```

> **O porquê do `ARTEX_LLM_PRIVATE_ENDPOINTS`:** por segurança (anti-SSRF), o ARTEX bloqueia endpoints de LLM que resolvem pra IP privado. O `host.docker.internal` resolve pro gateway (IP privado), então só é aceito se estiver nessa allowlist. O valor tem que ser exatamente o host:porta da Base URL.

**4. WSL2 com Docker nativo:** habilite o `host.docker.internal` via override do Compose:

```bash
cat > ~/ARTEX/docker-compose.override.yml << 'EOF'
services:
  artex:
    extra_hosts:
      - "host.docker.internal:host-gateway"
EOF
```

Confirme o nome do serviço principal no `docker-compose.yml`; se não for `artex`, ajuste.

## Etapa 4: equipar o worker com Kali, buildar e subir

O ARTEX tem duas imagens. O **painel** traz as ferramentas mas não executa no sandbox; o **worker** é quem roda os comandos. O worker padrão é um Debian minimalista (só nmap, curl e python), não Kali. Troque a base dele pra Kali, senão o agente leva "tool not found" em nikto, sqlmap, ffuf e nuclei.

**1. Equipe o worker com Kali.** Substitua o `Dockerfile.worker`:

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

**2. Builde todas as imagens.** Entram o worker e o egress-proxy. O egress-proxy é criado dinamicamente, e se você não buildar ele antes, a task cai com `sandbox runner unavailable`:

```bash
docker compose build artex artex-runner
docker compose --profile build-only build artex-worker artex-egress-proxy
```

**3. Suba a stack:**

```bash
docker compose up -d
```

**4. Primeiro acesso.** Pegue o token e abra a UI:

```bash
docker compose logs artex | grep "Setup token"
```

Abra `http://localhost:8787` e informe o token na tela `/setup`.

Confirme que o worker ficou Kali e equipado:

```bash
docker run --rm --entrypoint sh artex-worker:local -c 'grep PRETTY /etc/os-release; for t in nmap nikto sqlmap ffuf gobuster nuclei; do command -v $t >/dev/null && echo "OK $t" || echo "-- $t"; done'
```

Deve mostrar `Kali GNU/Linux` e tudo `OK`. As wordlists ficam em `/usr/share/seclists` e `/usr/share/wordlists`.

## Etapa 5: configurar o LLM (e por que vale usar Claude ou DeepSeek no planner)

O `.env` define o padrão, mas o ARTEX quer o perfil cadastrado na UI. Em **System → LLM → + Create**:

| Campo | Valor |
|---|---|
| Name | `ollama-local` |
| Format | **Ollama (local, no key needed)** |
| Model | `pentagi-qwen14` |
| Base URL | `http://host.docker.internal:11434` (sem `/v1`) |
| API Key | vazio |

Clique **Test connection** → **Healthy** → marque como **Active** (estrela).

> Se der **"endpoint URL host is not allowed"**, é o guard anti-SSRF bloqueando IP privado. Confirme `ARTEX_LLM_PRIVATE_ENDPOINTS=host.docker.internal:11434` no `.env` e `docker compose up -d`. Se der **"failed to resolve host"**, falta o `extra_hosts` (Etapa 3).

**O 14B local trava o planner.** Em objetivos multi-goal o modelo local esbarra em `planning made no dispatchable progress`. É limite de capacidade, não bug de config: um 14B executa um comando, mas tem dificuldade de orquestrar um plano de várias fases. Dois caminhos, os dois como perfil **Active**:

**Opção A — DeepSeek Flash (o barato, recomendado).** Tool calling estruturado, bom raciocínio, e custa centavos por milhão de tokens. API compatível com a da OpenAI:

| Campo | Valor |
|---|---|
| Format | **OpenAI** |
| Model | `deepseek-flash` |
| Base URL | `https://api.deepseek.com` (se der 404, tente `/v1`) |
| API Key | sua chave `sk-...` de platform.deepseek.com |

Use o nome `deepseek-flash`, que hoje aponta pro V4.1 Flash. A forma `deepseek/deepseek-v4.1-flash` é só pra gateways tipo OpenRouter. Não precisa mexer no `ARTEX_LLM_PRIVATE_ENDPOINTS` (aquilo é só pro Ollama local), e a chamada do LLM sai do painel, então não esbarra no egress do alvo.

**Opção B — Claude (raciocínio no topo, custo maior).**

| Campo | Valor |
|---|---|
| Format | **Anthropic** |
| Model | `claude-sonnet-5-5` |
| Base URL | `https://api.anthropic.com` (sem `/v1`) |
| API Key | sua chave `sk-ant-...` (de console.anthropic.com) |

O perfil ativo é compartilhado por todos os agentes, então o modelo de nuvem passa a planejar **e** executar. Deixe o local pra tasks pequenas e mecânicas.

## Etapa 6: alvo e aprovação de escopo (egress)

Por padrão o ARTEX não deixa o sandbox falar com a internet. Cada task tem um proxy de egress que só libera os domínios do **escopo aprovado**. É assim que o teste fica contido no alvo certo, e também como ele captura o tráfego que prova cada finding.

**Alvo externo (host público).** Não precisa conectar rede nenhuma, já que o alvo é acessível pela internet. Confirme que o ARTEX chega nele:

```bash
docker run --rm --network artex_default curlimages/curl -s -o /dev/null -w "%{http_code}\n" -m 10 http://SEU-ALVO/
```

Um `200`/`302` confirma. O `000` de dentro do `artex_runner-net` é esperado: a rede é isolada, e o egress real passa pelo proxy após a aprovação.

**Alvo local** (container seu, ex.: DVWA): suba sem expor portas e deixe-o alcançável pela rede do ARTEX. O acesso ainda passa pela aprovação de escopo.

**Aprovar o escopo.** Esse é o portão que libera o egress. Na task, em **Task Scope**, adicione o host ou domínio como **Root domain** e garanta que fique **enforced** (não "coverage/Agent"). Sem isso vem `egress denied: domain ... is not in task scope`. É uma aprovação do operador, uma vez por alvo, e funciona como deny-by-default.

**Ligue a captura de tráfego** na aba **Traffic**. Os findings provados dependem dela.

## Etapa 7: iniciar o teste

Pré-check: **modelo ativo** (Etapa 5), **escopo aprovado** (Etapa 6) e **captura ligada**.

Em **Tasks → nova task**, comece focado: uma fase por task. Objetivo grande demais estoura o contexto e trava o planner. Um exemplo de recon:

> Alvo autorizado: host `SEU-ALVO`, porta 80 (HTTP). Faça apenas reconhecimento: `nmap -sV -Pn SEU-ALVO`, tecnologias com `whatweb`/`httpx`, headers e arquivos reveladores. Não explore ainda.

Acompanhe em **Tool Execution** (comandos), **Findings** e **Traffic** (evidência). Para fuzzing, aponte as wordlists do Kali, ex.: `/usr/share/seclists/Discovery/Web-Content/common.txt`.

Enquanto roda, valide a GPU (se usar o modelo local):

```bash
ollama ps
```

## Verificação e troubleshooting

| Sintoma | Causa provável | Correção |
|---|---|---|
| Fluxo trava: `planning made no dispatchable progress` | 14B local não dirige o planner | Use DeepSeek (`deepseek-flash`) ou Claude (`claude-sonnet-5-5`) como perfil ativo (Etapa 5) |
| `sandbox runner unavailable` / `No such image: artex-egress-proxy:local` | Imagem do egress-proxy não foi buildada | `docker compose --profile build-only build artex-worker artex-egress-proxy` (Etapa 4) |
| Ferramentas "not available" (nikto/sqlmap/ffuf…) | Worker é Debian minimalista, não Kali | Troque o `Dockerfile.worker` pra base Kali e rebuilde (Etapa 4) |
| `egress denied: domain ... not in task scope` | Escopo não aprovado/enforced | Aprove o alvo em **Task Scope** como Root domain, enforced (Etapa 6) |
| LLM Test: `endpoint URL host is not allowed` | Guard anti-SSRF bloqueia IP privado | `ARTEX_LLM_PRIVATE_ENDPOINTS=host.docker.internal:11434` + `docker compose up -d` |
| LLM Test: `failed to resolve host` | `host.docker.internal` não resolve (WSL2) | `extra_hosts: host.docker.internal:host-gateway` no override (Etapa 3) |
| Compose não sobe: `required variable X missing` | Segredo vazio (`ARTEX_RUNNER_TOKEN`, etc.) | Gere com `openssl rand -hex 32` no `.env` |
| Alvo externo dá `000` só de dentro do `runner-net` | Rede do runner é isolada (by design) | Normal; o egress real passa pelo proxy após aprovar o escopo |

Logs da stack:

```bash
docker compose logs -f artex
```

## Modo `ARTEX_SANDBOX=off` (nmap e rede crua)

Por padrão o worker é isolado e o egress passa por um proxy HTTP/SOCKS, então **nmap e ferramentas de rede crua não funcionam** (o nmap faz DNS e TCP direto, ignora o proxy e retorna `Temporary failure in name resolution`). Pra rodar nmap dentro do ARTEX só com `ARTEX_SANDBOX=off`, que executa os comandos direto no painel, com rede normal.

**Equipar o painel com o arsenal Kali (necessário pro `off`).** No modo `off` as ferramentas rodam no **painel** (container `artex`), que por padrão é Debian e não tem nikto, gobuster, dirb nem whatweb. Quando falta uma, o ARTEX devolve `missing_executable`. A saída é trocar a base do painel por Kali numa imagem derivada, que copia o app original (`/app`) por cima do Kali já com o toolset:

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

> **A linha `CMD` é o que mais quebra.** A imagem Kali usa `bash` como comando padrão. Sem o `CMD` apontando pro `start.sh`, o container sobe, roda `bash`, sai com exit 0 e fica em `Restarting (0)`, e aí a UI responde `ERR_CONNECTION_REFUSED`. O build vai por stdin (`- < Dockerfile`) pra não mandar a pasta `keys` (root-restricted) no contexto.

Aponte o painel pra essa imagem no override e suba:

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

Confirme que o painel ficou **`Up`** (coluna COMMAND = `start.sh`, não `bash`) e que enxerga as ferramentas:

```bash
docker compose ps
docker compose exec artex sh -c 'grep PRETTY /etc/os-release; for t in nmap nikto dirb gobuster ffuf wfuzz whatweb sqlmap nuclei; do command -v $t >/dev/null && echo "OK $t" || echo "-- $t"; done'
```

Deve mostrar **Kali GNU/Linux Rolling** e tudo `OK`, e o `localhost:8787` abre. As wordlists do Kali ficam em `/usr/share/wordlists/` (ex.: `dirb/common.txt`, `dirb/big.txt`, `seclists/`); o `dirb/medium.txt` não existe por padrão. Pra voltar ao painel Debian, tire a linha `image:` do override e rode `docker compose up -d`.

**Limitar a saída de rede.** Dá pra restringir o egress no firewall do host aos domínios que você está testando, mesmo sem o proxy por task:

```bash
cd ~/ARTEX
echo "alvo.seulab.example" >> egress-guard/lists/scope-domains.txt
EGRESS_MODE=enforce docker compose -f docker-compose.yml -f docker-compose.egress.yml up -d
docker compose logs egress-guard | tail
```

Isso não conserta o `planning stalled` (limite do 14B no planner). Pra esse, use tasks atômicas (um comando por task) ou DeepSeek/Claude como perfil ativo. Dois detalhes: volte pra `ARTEX_SANDBOX=required` quando não precisar de nmap/rede crua, e rodar nmap fora do ARTEX (direto no Kali/WSL) não mexe no container.

## Limpeza

```bash
# Remove o alvo de treino
docker rm -f alvo-dvwa

# Para a stack do ARTEX (na pasta ~/ARTEX)
docker compose down
```

Para apagar também os volumes (banco e dados do ARTEX), use `docker compose down -v`. É irreversível: zera usuários, findings e tráfego capturado.

## Use só contra alvos autorizados

Rode isto apenas contra sistemas que você possui ou tem autorização explícita pra testar (seu lab, DVWA/Juice Shop ou um CTF autorizado). Teste sem autorização é crime na maioria dos países.

## Licença

MIT — veja [LICENSE](LICENSE).
