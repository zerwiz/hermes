## Hermes + Honcho (Local) — Planning

### Goal
Make the `hermes honcho` memory integration work reliably locally, while:
- keeping Honcho reachable by Hermes (no `connection refused`)
- ensuring Honcho uses the intended local model (`qwen3.5:9b-32k`)
- reducing “always-on” LLM usage (Honcho should call the model mostly when it has work)

### Current issues
1. Hermes “Honcho init failed” shows `Connection refused`, which means the Honcho API endpoint Hermes is pointing to is not running/listening.
2. Hermes/Honcho may be using the wrong base URL/port if we change Honcho to run on a different port.

### Proposed steps (safe + reversible)
1. Keep documentation under Hermes home: `~/.hermes/docs/Hermes_Honcho_connection.md`.
2. Reconfigure the local Honcho stack (`honcho-server/`):
   - switch model names to `qwen3.5:9b-32k`
   - disable background “dreaming” to reduce constant LLM calls
   - expose Honcho API on a dedicated port (not `:8000`)
3. Update client configs:
   - `~/.honcho/config.json` base URL
   - `~/.hermes/config.yaml` Honcho base URL
4. Restart the Honcho stack and verify with:
   - `curl` to the Honcho API health/root endpoint
   - `hermes honcho status`

