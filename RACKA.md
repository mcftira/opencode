# RACKA Code

**racka-code** az [opencode](https://github.com/sst/opencode) forkja, a helyi magyar AI stackhez előre beállítva: DGX Spark (Qwen3.6, 35B) mint ügynök-agy + Racka-4B magyar modell ízesítésnek.

*An opencode fork preconfigured for a local Hungarian AI stack: DGX Spark (Qwen3.6, 35B) as the agent brain + Racka-4B for Hungarian flavor.*

## Quickstart

1. Másold a repo `opencode.racka.json` fájlját ide: `~/.config/opencode/opencode.json` (Windows: `%USERPROFILE%\.config\opencode\opencode.json`).
2. A `racka` providernél írd be a saját HF endpoint URL-t és tokent.
3. Gyenge modellnél (pl. racka) kapcsold be a tokenkorlátot:

```bash
# Git Bash
export OPENCODE_EXPERIMENTAL_OUTPUT_TOKEN_MAX=4096
```

4. Futtasd:

```bash
opencode run -m spark/spark-coder "Create hello.py that prints szia vilag"
```

## A két modell szerepe

- **spark-coder** (Qwen3.6-35B-A3B, DGX Spark): az ügynök agya. Kódolás, többlépéses feladatok, tool-calling — ezt használd alapból.
- **racka** (elte-nlp 4B, HF endpoint): magyar csevegés, ízesítés. **Nem ügynökagy** — a nagy system prompt + sok eszköz összezavarja. Csak chat-re, kis promptokra.

## HF Inference Endpoint + Windows: az SSE-csapda

Az opencode (bun `fetch`) a Hugging Face Inference Endpointek SSE-streamjével Windows alatt elakad (a kérés sosem fejeződik be, curl-lel viszont működik). Megoldás: egy kis helyi strip-proxy, ami továbbadja a streamet:

```
opencode  →  http://127.0.0.1:8788/v1  →  HF endpoint
```

A shim forrása a `racka-chat` repóban: `racka-shim.mjs` (Node ≥ 18, nulla függőség).
Indítása: `node racka-shim.mjs`, majd a `racka` provider `baseURL`-je legyen `http://127.0.0.1:8788/v1`.

(A LAN-on futó `spark` providernél nincs ilyen probléma, ott mehet direktben.)

## Tokenkorlátok

- `OPENCODE_EXPERIMENTAL_OUTPUT_TOKEN_MAX=4096` — globális output-plafon (a 32K default miatt a 40K-s racka ablak túlcsordul, és a build↔compaction ciklus végtelenül pörög).
- Modell-nívó: `provider.<name>.models.<id>.limit.context` / `.output` a configban.

## Magyarítás a forkban

- `packages/tui/src/ui/dialog-prompt.tsx` — a státuszszöveg „dolgozom…”.
- A spinner-képek (braille) szándékosan maradtak az eredetiek — a `SPINNER_FRAMES` tömb csak animációs képkockákat tartalmaz, nem szavakat.

## Upstream követés

A fork a `v1.18.7` tagnél ágazik el (`racka-code` branch). A 2.0-preview (`packages/cli`, „lildax") szándékosan nincs használva — a klasszikus `packages/opencode` CLI a kiindulás.
