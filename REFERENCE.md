# GbotS1 · Status Monitor — Reference

## Role
Observer/coordinator. Polls hosts and jobs, summarises health, and publishes status pages. Read-only by design.

## Pattern
Chaucer / BioLama: each app = instructions + reference + a playable card deck (`PLAY.html`) + machine-readable `TASKS.json`.

## Step catalogue
- `step-01` Enumerate hosts: List every host with reachability, free disk and load.
- `step-02` Enumerate jobs: List running, finished and failed jobs per host.
- `step-03` Check thresholds: Flag disk below floor, stale heartbeats, and failed jobs.
- `step-04` Render the board: Produce a status board: one card per host, one row per job.
- `step-05` Hand off: Send flags to the executor lane; the monitor itself changes nothing.

## Data rules
- No credentials, tokens, keys, or personal data in the repository.
- Local configuration lives in git-ignored `config.local.json`.
- Media and private files stay outside git (see `.gitignore`).

## Model
Local Ollama by default at `http://127.0.0.1:11434`; see `SOP-OllamaDefault.md`.

## Versioning
Write-forward commits; a host-side job may auto-commit every five minutes after a secret scan. No force-push.
