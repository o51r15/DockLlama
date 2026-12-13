# Upgrading from v1

v2 is a rebuild: settings live in DockLlama's database and are changed from the web page, not in
`config.yaml`. Your v1 setup can be brought over.

> **If your v1 compose file uses `:latest`**, your next `docker compose pull` gets v2, which won't read
> v1's `config.yaml` or data. To stay on v1 for now, change the image to `ghcr.io/o51r15/dockllama:dev`
> (the last v1 build) before pulling. When you're ready, follow the steps below.

1. Start v2 with the [compose file](../README.md#install) (a new data volume; v1's isn't reused) and
   go through the setup guide, or skip ahead.
2. Bring over v1's setup, either way:
   - **Settings → Account → Bring over a DockLlama v1 setup**: pick your old `config.yaml`, check the
     preview, **Import**.
   - Or, to include the notes and alert URLs you saved in v1's web page (they're in v1's database):
     ```bash
     docker cp /path/to/config.yaml dockllama:/tmp/config.yaml
     docker cp /path/to/old/dockllama.db dockllama:/tmp/old.db
     docker exec -it dockllama dockllama import-v1 /tmp/config.yaml --db /tmp/old.db --dry-run
     docker exec -it dockllama dockllama import-v1 /tmp/config.yaml --db /tmp/old.db
     ```

What comes across: which containers are watched, notes ("context prompts"), ignore and known
patterns, restart groups (`dependency_groups` in order, otherwise `compose_group`),
alert URLs (Apprise URLs work unchanged), the check interval, restart limits and the digest time.

What doesn't: v1's Ollama address and model (connect it in Settings → AI, which checks it and suggests
a model), per-container models (DockLlama 2 checks every container with one model), containers on other Docker hosts (add those machines in Settings → Machines), and history.

v2 starts in **Watch only**. If v1 was restarting containers (`dry_run: false`), those containers are
allowed to restart, so switching to Auto-restart restores what v1 did.

You no longer need `--group-add`, a mounted `config.yaml`, or `TZ`.

## What v1 taught us

v1 worked: it watched 18+ containers every day and caught real problems. Using it is what showed
where it needed to go, and those lessons shaped the rewrite.

- One place for settings. Settings lived partly in `config.yaml` and partly in the database, and the web
  page edited the YAML by pattern-matching. In v2 everything lives in the database and is changed from the
  web page. There are no files to edit.
- One way to talk to the AI. Requests to Ollama were built in five different places, so a fix in one
  didn't reach the others. The context size wasn't always sent, so the same model gave different results on
  different machines. v2 builds every request in one place.
- Finish features end to end, or leave them out. The knowledge base, saved base prompts and known
  patterns in the prompt editor looked done but never reached the AI's evaluations. v2 has fewer features,
  each connected all the way through.
- When in doubt, say so. If the AI call failed, v1 reported the container as healthy, which could hide a
  real outage. v2 says "couldn't check" and why.
- Don't fight Docker. v1 could restart crash loops and out-of-memory kills, which Docker already
  restarts, and its restart limit had no time window. v2 leaves those to Docker, alerts instead, and limits
  restarts per rolling hour. Stopping a container on purpose no longer raises an alarm either.
- Test models where they run. Benchmarking showed the same model scores and runs differently on
  different hardware. It also showed that the scoring rules themselves had mistakes (whether a restart helps
  an out-of-memory loop). v2 tests every model on the user's own AI server, with the corrected rules.
- Built for people who aren't experts. Group IDs, a config file, scripts loaded from the internet and an
  x86-only image were fine for its author and a wall for anyone else. v2 is one compose file and a setup
  guide in the browser, works offline, and runs on a Raspberry Pi.

The v1 code is kept at the [`v1-final`](https://github.com/o51r15/DockLlama/tree/v1-final) tag.
