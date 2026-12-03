# GbotS1 · Status Monitor — Instructions

## Prerequisites
- Git, a browser, and (optional) a local Ollama daemon at `http://127.0.0.1:11434` (see `SOP-OllamaDefault.md`).

## Play it
Open `PLAY.html` in a browser. It works offline and walks you through each step below. Progress is kept in your browser only.

## Run it
1. **Enumerate hosts** — List every host with reachability, free disk and load.
2. **Enumerate jobs** — List running, finished and failed jobs per host.
3. **Check thresholds** — Flag disk below floor, stale heartbeats, and failed jobs.
4. **Render the board** — Produce a status board: one card per host, one row per job.
5. **Hand off** — Send flags to the executor lane; the monitor itself changes nothing.

## Guardrails
- Write-forward: every run appends; nothing is overwritten or deleted.
- Any external act (posting, sending, publishing) needs explicit owner approval.
- Run a secret scan before every commit.
