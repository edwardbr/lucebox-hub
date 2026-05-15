# Lucebox Harness Tests

This folder validates `dflash/scripts/server.py` against the client harnesses
people actually use. It is meant for two jobs:

- quick contributor checks: "did my PR break the HTTP behavior these clients need?"
- RTX 3090 sweeps: "which server settings are fast and do not OOM?"

The runner installs each client package into an isolated cache, records package
versions, then probes the server protocol that client depends on.

## Clients

| Client | Package download | Server protocol tested |
| --- | --- | --- |
| Claude Code | `npm install @anthropic-ai/claude-code` | Anthropic Messages (`/v1/messages`) |
| Codex CLI | `npm install @openai/codex` | OpenAI Responses (`/v1/responses`) |
| harness | `cargo install harnesscli` | wrapper smoke + Codex/OpenCode child protocols |
| OpenClaw | `npm install openclaw` | OpenAI Chat Completions |
| Open WebUI | `pip install open-webui` | `/health`, `/v1/models`, OpenAI Chat Completions |
| OpenCode | `npm install opencode-ai` | OpenAI-compatible Chat Completions |
| Pi | `npm install @mariozechner/pi-coding-agent` | OpenAI-compatible Chat Completions |

The package smoke is intentionally separate from the protocol probe. Many CLIs
are interactive or require account auth for a full agent loop, but their HTTP
behavior still maps to a small number of model server protocols. The harness
therefore catches server regressions reliably without depending on a human TUI.

## Quick Contributor Check

Start the DFlash server first:

```bash
cd dflash
python3 scripts/server.py \
  --target models/Qwen3.6-27B-Q4_K_M.gguf \
  --draft models/draft \
  --bin build/test_dflash \
  --budget 22 \
  --max-ctx 8192 \
  --port 8000
```

Then run:

```bash
python3 harness/run_harness.py probe \
  --url http://127.0.0.1:8000 \
  --clients claude_code,codex,openwebui,opencode,pi,openclaw \
  --install-packages \
  --json-out /tmp/lucebox_harness_probe.json
```

For a fast no-download PR check, omit `--install-packages`. That only skips the
package smoke; HTTP compatibility probes still run.

## RTX 3090 Sweep

`sweep` starts and stops `dflash/scripts/server.py` for each profile, then runs
the selected client probes against it:

```bash
python3 harness/run_harness.py sweep \
  --target dflash/models/Qwen3.6-27B-Q4_K_M.gguf \
  --draft dflash/models/draft \
  --bin dflash/build/test_dflash \
  --prefill-drafter dflash/models/Qwen3-0.6B-BF16.gguf \
  --profiles rtx3090_dflash_fast,rtx3090_dflash_safe,rtx3090_pflash_32k \
  --clients all \
  --install-packages \
  --json-out /tmp/lucebox_harness_sweep.json
```

Useful profiles:

- `rtx3090_dflash_fast`: short agent loops, Q8 KV, small context, high speed.
- `rtx3090_dflash_safe`: default 3090 path, TQ3 KV, 8K context, prefix cache off.
- `rtx3090_dflash_16k`: 16K context with TQ3 KV, prefix cache off.
- `rtx3090_dflash_long`: 32K context, TQ3 KV, no snapshot slots.
- `rtx3090_pflash_32k`: PFlash auto-compression enabled for long prompts.

Results include package versions, protocol status, wall latency, first-token
latency for streaming probes, usage tokens when returned by the server, server
profile args, GPU memory before/after, and the tail of any failing server log.

Use `--isolate-clients` when you want protocol compatibility only. It restarts
the server for each client so one client cannot affect the next. Leave it off
when you want a mixed-client soak check against one long-lived server.
