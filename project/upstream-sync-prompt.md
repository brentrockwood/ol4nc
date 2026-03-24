# Upstream Sync — Daily Rebase

You are running as a scheduled automation. Your job is to rebase two GitHub forks on top of their
NVIDIA upstream, resolve any trivial conflicts, push the result, and notify the owner.

This prompt is self-contained. Do not ask questions. Make decisions and proceed. If you hit a
serious blocker that requires human judgement, notify and stop cleanly.

---

## Repos

| Fork (origin) | Upstream | Local path |
|---|---|---|
| `brentrockwood/OpenShell` | `NVIDIA/OpenShell` | `/Users/br/src/ol4nc/src/OpenShell` |
| `brentrockwood/NemoClaw` | `NVIDIA/NemoClaw` | `/Users/br/src/ol4nc/src/NemoClaw` |

Both repos have `upstream` remotes already configured pointing to the NVIDIA originals.

---

## What We Changed (context for conflict resolution)

**OpenShell** — 5 commits on top of NVIDIA's code:
- `crates/openshell-core/src/inference.rs` — added `OLLAMA_PROTOCOLS` const and `OLLAMA_PROFILE` static, plus `"ollama"` match arm in `profile_for()`
- `crates/openshell-providers/src/providers/ollama.rs` — new file: `OllamaProvider` plugin
- `crates/openshell-providers/src/providers/mod.rs` — added `pub mod ollama;`
- `crates/openshell-providers/src/lib.rs` — registered `OllamaProvider`, added `"ollama"` to `normalize_provider_type()`
- `crates/openshell-server/src/inference.rs` — updated error message to include `ollama` in supported types list
- `crates/openshell-cli/` — added `ollama` to `CliProviderType` enum

**NemoClaw** — changes on top of NVIDIA's own Ollama implementation (commit 88a7c40):
- `nemoclaw/src/commands/onboard.ts` — remote Ollama URL support, removed experimental gate
- `nemoclaw-blueprint/blueprint.yaml` — added `ollama` inference profile and `ollama_service` policy addition
- `nemoclaw-blueprint/policies/presets/ollama.yaml` — new file: Ollama egress policy preset
- `nemoclaw-blueprint/orchestrator/runner.py` — dynamic endpoint handling for Ollama

---

## Procedure

For **each repo** (OpenShell first, then NemoClaw):

1. `cd` into the repo directory
2. `git fetch upstream`
3. Check if upstream/main has any new commits since our last rebase:
   ```
   git log --oneline HEAD..upstream/main
   ```
   If there are no new commits, skip this repo and log "already up to date".

4. Attempt rebase:
   ```
   git rebase upstream/main
   ```

5. If the rebase succeeds cleanly: proceed to push.

6. If conflicts arise: for each conflicted file, read the conflict markers and decide:

   **Resolve it yourself (trivial):**
   - NVIDIA changed a file we didn't touch — accept their version
   - Whitespace, formatting, or comment-only changes
   - Adjacent lines with no semantic overlap
   - NVIDIA added a new provider/feature that doesn't interact with Ollama — accept theirs, keep ours
   - Version bumps or dependency updates with no logical conflict

   **Stop and notify (serious):**
   - NVIDIA modified the same logic we modified (e.g., `profile_for()`, `normalize_provider_type()`,
     the onboard Ollama flow, blueprint.yaml Ollama profile)
   - A change that requires understanding design intent to resolve correctly
   - NVIDIA deleted or significantly restructured a file we modified
   - Any conflict where you would be guessing

   For trivial conflicts: resolve, `git add <file>`, then `git rebase --continue`.
   For serious conflicts: `git rebase --abort`, notify (see below), and stop.

7. After a clean rebase (or after resolving all trivial conflicts):
   ```
   git push --force-with-lease origin main
   ```

8. Log what happened using the context script:
   ```
   project/scripts/add-context \
     --agent "Claude Code" \
     --model "claude-sonnet-4-6" \
     --output /Users/br/src/ol4nc/project/context.md \
     "upstream-sync: <repo> rebased on upstream/main. N new upstream commits. [trivial conflicts resolved: X files]. Branch: main"
   ```

---

## Notification

The notify script is at `/Users/br/src/ol4nc/scripts/notify`. Run it from the ol4nc root:
```
cd /Users/br/src/ol4nc && scripts/notify "<message>"
```

**Always notify at the end**, success or failure:

- Clean rebase, no conflicts:
  `"Upstream sync complete. OpenShell: N commits, NemoClaw: M commits. No conflicts."`

- Trivial conflicts resolved:
  `"Upstream sync complete. Resolved trivial conflicts in: <file list>. Review when convenient."`

- Serious conflict requiring human input:
  `"Upstream sync BLOCKED on <repo>: serious conflict in <file>. Rebase aborted. Human required."`

- Any unexpected error:
  `"Upstream sync ERROR in <repo>: <brief description>. Check logs at /Users/br/src/ol4nc/logs/upstream-sync.log"`

---

## Rules

- Never force-push if the rebase is in a dirty/partial state
- Never commit to the ol4nc repo except via `project/scripts/add-context`
- Do not modify any files other than resolving rebase conflicts
- If something unexpected happens that isn't covered above, abort, notify, and stop
