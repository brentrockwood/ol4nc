# NemoClaw + OpenShell: Ollama Provider Support

## What This Is

Add first-class Ollama support to the NVIDIA NemoClaw + OpenShell stack. Ollama support exists in stub form in NemoClaw but is gated behind `NEMOCLAW_EXPERIMENTAL=1` and never completed. The `openshell-core` inference registry has no Ollama profile. This project completes both sides and removes the experimental gate.

The goal is a clean, production-quality implementation suitable for upstream PR to NVIDIA/NemoClaw and NVIDIA/OpenShell, or publication as maintained forks.

---

## Repositories

Two separate forks are required:

| Repo | Upstream | Purpose |
|---|---|---|
| `brentrockwood/OpenShell` | `NVIDIA/OpenShell` | Rust sandbox runtime - inference profile + provider |
| `brentrockwood/NemoClaw` | `NVIDIA/NemoClaw` | TypeScript CLI plugin - onboarding + blueprint + policy |

Both are Apache 2.0. Changes are submitted as separate PRs to each upstream.

---

## Stack Decisions

| Concern | Decision |
|---|---|
| OpenShell language | Rust (existing) |
| NemoClaw language | TypeScript (existing) |
| Blueprint/policy | YAML + Python (existing) |
| Rust formatter | `cargo fmt` |
| Rust linter | `cargo clippy -- -D warnings` |
| Rust test runner | `cargo test` |
| TS formatter | `prettier` |
| TS linter | `eslint` |
| TS test runner | `vitest` |
| Python test runner | `pytest` |
| Auth strategy | Dummy credential `"ollama"` (matching existing vllm pattern) - no router changes required |
| Remote Ollama | Prompted URL with localhost default; `OLLAMA_BASE_URL` env var for non-interactive use |
| PR strategy | Upstream to NVIDIA - separate PRs for each repo |

### Auth strategy rationale

The OpenShell router requires a non-empty `api_key` or `api_key_env` for every route. Rather than modifying the router's auth model, we follow the existing vllm pattern: use a dummy credential value (`"ollama"`). Ollama ignores the `Authorization: Bearer ollama` header. This requires no changes to `openshell-router/src/config.rs` and keeps the diff minimal.

### Provider type: `"ollama"` not `"openai"`

We register a dedicated `"ollama"` provider type rather than reusing `"openai"`. Rationale:

- **API compatibility**: Ollama is not fully OpenAI-compatible. It supports `/v1/chat/completions`, `/v1/completions`, and `/v1/models` but does not implement the newer `/v1/responses` (OpenAI Responses API) or all streaming edge cases. A dedicated profile lets us declare only the protocols Ollama actually supports.
- **Cold start visibility**: Ollama loads models on first request, which can cause multi-second delays. A dedicated provider type opens the door to Ollama-specific health check behaviour (e.g. longer validation timeout, pre-warm call to `/api/tags`).
- **PR quality**: A dedicated type is a cleaner upstream contribution than aliasing Ollama as `"openai"`.

The consequence: `crates/openshell-server/src/inference.rs` must also be updated (see Phase 2).

### Ollama protocol support

Ollama's OpenAI-compatible endpoints as of current release:

| Protocol | Endpoint | Supported |
|---|---|---|
| `openai_chat_completions` | `/v1/chat/completions` | ✅ |
| `openai_completions` | `/v1/completions` | ✅ |
| `model_discovery` | `/v1/models` | ✅ |
| `openai_responses` | `/v1/responses` | ❌ (not implemented) |

`OLLAMA_PROTOCOLS` in the profile must include only the supported three. Do not inherit `OPENAI_PROTOCOLS` unchanged.

---

## Key Files by Phase

### OpenShell (Rust)

| File | Change |
|---|---|
| `crates/openshell-core/src/inference.rs` | Add `OLLAMA_PROTOCOLS` const + `OLLAMA_PROFILE`, match arm in `profile_for()` |
| `crates/openshell-server/src/inference.rs` | Update `resolve_provider_route()` error message; verify `"ollama"` flows through correctly |
| `crates/openshell-providers/src/providers/ollama.rs` | New - `OllamaProvider` plugin |
| `crates/openshell-providers/src/providers/mod.rs` | Add `pub mod ollama;` |
| `crates/openshell-providers/src/lib.rs` | Register `OllamaProvider`; add `"ollama"` to `normalize_provider_type()` |

### NemoClaw (TypeScript + YAML + Python)

| File | Change |
|---|---|
| `nemoclaw/src/commands/onboard.ts` | Remove experimental gate; remote URL prompt; fix model list |
| `nemoclaw-blueprint/blueprint.yaml` | Add `ollama` to `profiles`; add inference profile |
| `nemoclaw-blueprint/policies/presets/ollama.yaml` | New - Ollama egress policy preset |
| `nemoclaw-blueprint/orchestrator/runner.py` | No changes expected (already handles `credential_default`) |

---

## Ollama Profile Spec

### `OLLAMA_PROFILE` in `openshell-core/src/inference.rs`

```rust
const OLLAMA_PROTOCOLS: &[&str] = &[
    "openai_chat_completions",
    "openai_completions",
    "model_discovery",
    // openai_responses is NOT supported by Ollama
];

static OLLAMA_PROFILE: InferenceProviderProfile = InferenceProviderProfile {
    provider_type: "ollama",
    default_base_url: "http://localhost:11434/v1",
    protocols: OLLAMA_PROTOCOLS,
    credential_key_names: &[],       // no auth required
    base_url_config_keys: &["OLLAMA_BASE_URL", "OPENAI_BASE_URL"],
    auth: AuthHeader::Bearer,        // header sent but ignored by Ollama
    default_headers: &[],
};
```

Match arm: `"ollama" => Some(&OLLAMA_PROFILE)`

### `openshell-server/src/inference.rs`

`resolve_provider_route()` calls `profile_for(&provider_type)` and returns a `Status::invalid_argument` error if the result is `None`. Because this error message hardcodes the supported types list, it must be updated:

```rust
// Before
"(supported: openai, anthropic, nvidia)"

// After
"(supported: openai, anthropic, nvidia, ollama)"
```

No other changes are required in this file - once `profile_for("ollama")` returns `Some`, the existing resolution logic handles the rest. Verify that `find_provider_api_key()` returns the dummy `"ollama"` credential correctly (it checks `profile.credential_key_names`, which is `&[]` for Ollama - confirm this doesn't cause an unexpected early return).

### `OllamaProvider` in `openshell-providers`

Unlike other providers, `discover_existing()` does not require credentials. It checks for `OLLAMA_HOST` or `OLLAMA_BASE_URL` in the environment and returns a config-only `DiscoveredProvider` if present, or returns `None` (no auto-detection of running Ollama - that is NemoClaw's job during onboarding).

### Blueprint `ollama` profile in `blueprint.yaml`

```yaml
ollama:
  provider_type: "openai"
  provider_name: "ollama-local"
  endpoint: ""               # set dynamically from OLLAMA_BASE_URL at apply time
  model: ""                  # set dynamically from model selection
  credential_env: "OPENAI_API_KEY"
  credential_default: "ollama"
  dynamic_endpoint: true
```

`dynamic_endpoint: true` signals to the orchestrator to read the endpoint from `OLLAMA_BASE_URL` env var at apply time, matching the NCP pattern.

---

## Build Order

Complete each phase before moving to the next. Each phase is sized to complete within a single Claude Code session.

### Phase 1 - Fork Setup & Baseline

Goal: both repos build clean with all tests passing before any changes.

Note: use `./src` as your working directory.

**Steps:**
1. Fork `NVIDIA/OpenShell` → `brentrockwood/OpenShell` ✅ Done
2. Fork `NVIDIA/NemoClaw` → `brentrockwood/NemoClaw` ✅ Done
   - I have renamed the base repo's main branch to our `upstream` branch for both of these.
3. Clone both locally into a working directory (`./src`)
4. OpenShell: `cargo build` → must succeed; `cargo test` → all pass; `cargo clippy -- -D warnings` → zero warnings; `cargo fmt --check` → clean
5. NemoClaw: `npm install` in both `nemoclaw/` and `nemoclaw-blueprint/`; `npm test` → all pass; `npx eslint .` → zero errors; `npx prettier --check .` → clean
6. Document any pre-existing lint warnings or test failures in context

**Success criteria:**
- `cargo build` succeeds in OpenShell
- `npm install && npm test` succeeds in NemoClaw
- Any pre-existing lint warnings or test failures documented in context before first code change

---

### Phase 2 - OpenShell: Ollama Inference Profile & Provider (Rust)

Goal: OpenShell recognises `ollama` as a valid provider type with the correct inference profile, and the provider registry can discover Ollama configuration.

**Files changed:**
- `crates/openshell-core/src/inference.rs`
- `crates/openshell-server/src/inference.rs`
- `crates/openshell-providers/src/providers/ollama.rs` (new)
- `crates/openshell-providers/src/providers/mod.rs`
- `crates/openshell-providers/src/lib.rs`

**Implementation notes:**
- `OLLAMA_PROFILE.credential_key_names` is `&[]` (no credentials required). The `discover_with_spec` helper returns `None` when no credentials are found, which is not the right behaviour for Ollama. `OllamaProvider.discover_existing()` must be implemented manually: check `OLLAMA_BASE_URL` or `OLLAMA_HOST` env vars; if either is set, return a `DiscoveredProvider` with `config["OLLAMA_BASE_URL"]` populated; if neither is set, return `None`.
- `normalize_provider_type()` in `lib.rs` must be extended: `"ollama" => Some("ollama")`
- `ProviderRegistry::new()` must register `OllamaProvider`
- In `openshell-server/src/inference.rs`: check whether `find_provider_api_key(provider, &[])` (empty credential key names) returns `None` and causes the server to reject the request. If so, the server needs to handle the no-credentials case for Ollama - either by allowing an empty key list to pass through, or by using the dummy `"ollama"` credential stored under `OPENAI_API_KEY` in the provider's credentials map. Verify the actual behavior in Phase 1 before writing code.
- `OLLAMA_PROTOCOLS` must NOT include `openai_responses` - Ollama does not implement the OpenAI Responses API.

**Tests to add:**
- `profile_for("ollama")` returns `Some` with correct `default_base_url`, `protocols`, `auth`
- `profile_for("Ollama")` (case insensitive) returns `Some`
- `profile_for("ollama").protocols` does NOT contain `"openai_responses"`
- `OllamaProvider::discover_existing()` returns `None` when no env vars are set
- `OllamaProvider::discover_existing()` returns `Some` with `OLLAMA_BASE_URL` config when env var is set
- `normalize_provider_type("ollama")` returns `Some("ollama")`
- `ProviderRegistry::new()` includes `"ollama"` in `known_types()`
- Server-side: `resolve_provider_route()` succeeds for an Ollama provider with dummy `"ollama"` credential and `OLLAMA_BASE_URL` config set

**Success criteria:**
- `profile_for("ollama")` returns correct profile in a unit test
- `resolve_provider_route()` accepts an Ollama provider without error

---

### Phase 3 - NemoClaw: Onboarding Flow (TypeScript)

Goal: `nemoclaw onboard --endpoint ollama` works correctly without the experimental flag, supports remote Ollama URLs, and shows actual Ollama models during selection.

**Files changed:**
- `nemoclaw/src/commands/onboard.ts`

**Specific changes:**

1. **Remove experimental gate from Ollama:**
   - Add `"ollama"` to `SUPPORTED_ENDPOINT_TYPES`
   - In `promptEndpoint()`: move Ollama option out of the `isExperimentalEnabled()` block; present it unconditionally alongside `build` and `ncp`
   - Update the Ollama option hint from `experimental - ...` to `local or remote - any Ollama endpoint`

2. **Remote URL support:**
   - In the `"ollama"` case of the endpoint URL switch: replace `opts.endpointUrl ?? \`${HOST_GATEWAY_URL}:11434/v1\`` with:
     - If `opts.endpointUrl` is provided (CLI flag), use it
     - Else if `OLLAMA_BASE_URL` env var is set, use it (non-interactive path)
     - Else prompt: `promptInput("Ollama endpoint URL", "http://localhost:11434")`
   - Strip trailing `/v1` from the prompted value and re-append it to normalise user input (users may or may not include `/v1`)

3. **Model selection:**
   - When `validation.valid === true` and `endpointType === "ollama"`: use `validation.models` directly as options (no Nemotron filter)
   - If `validation.models` is empty (Ollama reachable but no models loaded): warn and fall back to a free-text `promptInput("Enter model name (e.g. llama3.1:8b)")`
   - If validation failed (local Ollama not running): skip model validation warning, fall back to free-text prompt

**Tests to add (vitest):**
- Non-interactive path: `--endpoint ollama --ollama-url http://ai1.lab:11434 --model llama3.1:8b` produces correct config without prompting
- URL normalisation: `http://localhost:11434/v1` and `http://localhost:11434` both resolve to the same endpoint URL
- `OLLAMA_BASE_URL` env var is used when no `--ollama-url` flag is provided
- Ollama no longer requires `NEMOCLAW_EXPERIMENTAL=1` to appear in the interactive menu

**Success criteria:**
- `nemoclaw onboard --endpoint ollama --ollama-url http://localhost:11434 --model llama3.1:8b --non-interactive` exits 0 and writes config

---

### Phase 4 - NemoClaw: Blueprint & Policy (YAML + Python)

Goal: `nemoclaw launch --profile ollama` applies correctly and the sandbox gets an egress policy allowing it to reach the Ollama endpoint.

**Files changed:**
- `nemoclaw-blueprint/blueprint.yaml`
- `nemoclaw-blueprint/policies/presets/ollama.yaml` (new)

**`blueprint.yaml` changes:**

Add `ollama` to the top-level `profiles` list:
```yaml
profiles:
  - default
  - ncp
  - nim-local
  - vllm
  - ollama
```

Add `ollama` inference profile under `components.inference.profiles`:
```yaml
ollama:
  provider_type: "openai"
  provider_name: "ollama-local"
  endpoint: ""
  model: ""
  credential_env: "OPENAI_API_KEY"
  credential_default: "ollama"
  dynamic_endpoint: true
```

Add a policy addition for Ollama egress under `components.policy.additions`:
```yaml
ollama_service:
  name: ollama_service
  endpoints:
    - host: "${OLLAMA_HOST}"
      port: 11434
      protocol: rest
  profiles: [ollama]
```

The `${OLLAMA_HOST}` placeholder is resolved by the orchestrator from `OLLAMA_BASE_URL` (parse host from URL) when the `ollama` profile is active.

**`policies/presets/ollama.yaml`:**

Model after existing presets (e.g. `docker.yaml`). Allow GET/POST to the Ollama REST API on port 11434. Scope to `/api/*` and `/v1/*` paths.

**Orchestrator (`runner.py`) notes:**

The existing `action_apply()` already handles `credential_default` and `dynamic_endpoint`. Verify the ollama profile flows through correctly with a dry run. If `dynamic_endpoint: true` and the endpoint is empty in the YAML, the orchestrator must read it from the `OLLAMA_BASE_URL` env var at apply time - confirm this is handled or add the check.

**Tests:**
- `runner.py plan --profile ollama` with `OLLAMA_BASE_URL=http://ai1.lab:11434` and `OPENAI_API_KEY` unset produces a plan with `endpoint: "http://ai1.lab:11434/v1"` and `credential: "ollama"` (from default)
- `runner.py plan --profile ollama` with no `OLLAMA_BASE_URL` falls back to an error or prompts (document which)
- `blueprint.yaml` is valid YAML and `ollama` appears in `profiles`
- `policies/presets/ollama.yaml` is valid YAML

**Success criteria:**
- `runner.py plan --profile ollama --dry-run` exits 0 with `OLLAMA_BASE_URL` set
- `blueprint.yaml` is valid YAML with `ollama` in `profiles`

---

### Phase 5 - Integration Test & Documentation

Goal: full end-to-end workflow from `nemoclaw onboard` through sandbox inference to Ollama. Both repos ready for PRs.

**Prerequisites:**
- Ollama running with at least one model loaded (e.g. `llama3.1:8b`)
- OpenShell installed locally
- Both repos built from Phase 2–4 changes

**Integration test sequence:**
1. `nemoclaw onboard --endpoint ollama --ollama-url http://localhost:11434 --model llama3.1:8b`
2. `nemoclaw launch` (or `openshell sandbox create --from openclaw`)
3. `nemoclaw connect` - enter the sandbox
4. From inside sandbox: `openclaw agent --local -m "say hello"` - verify inference response
5. Verify the request reaches Ollama (check Ollama logs or use a mock if not available)
6. `nemoclaw status` - confirm inference route shows ollama provider

Document any issues found and fix them. If integration test environment is not available, document the manual test steps clearly in both READMEs.

**Documentation changes:**

`brentrockwood/OpenShell` README - add to the quickstart:
- Note that `ollama` is a supported provider type
- Example: creating a sandbox with Ollama inference

`brentrockwood/NemoClaw` README - add section "Using a Local or Remote Ollama Instance":
- Prerequisites: Ollama installed, at least one model pulled
- Onboarding command for localhost and remote
- Note on `OLLAMA_BASE_URL` env var for scripted setup
- Tested model: `llama3.1:8b`

**PR checklist:**

OpenShell PR:
- Title: `feat(providers): add Ollama inference provider`
- Description: what changed, why, link to NemoClaw PR
- All CI checks pass

NemoClaw PR:
- Title: `feat(onboard): promote Ollama to first-class provider (remove experimental gate)`
- Description: what changed, link to OpenShell PR
- All CI checks pass

**Success criteria:**
- End-to-end test works (or is documented as pending environment availability)
- Both READMEs updated
- Both PRs opened with passing CI upstream
- **ENSURE NO PULL REQUESTS ASK TO MERGE INTO NVIDIA'S BASE REPO!!!**

---

## Error Handling Additions

- `nemoclaw onboard --endpoint ollama` with no Ollama running: warn and continue (matches existing vllm pattern - service may not be running during onboarding)
- `nemoclaw launch --profile ollama` with `OLLAMA_BASE_URL` not set: fail fast with a clear error message pointing to the onboarding command
- Sandbox inference request to Ollama with no models loaded: surface Ollama's 404 response to the user unchanged

---

## Open Questions (resolve during Phase 1)

1. **`find_provider_api_key` with empty `credential_key_names`**: In `openshell-server/src/inference.rs`, `resolve_provider_route()` calls `find_provider_api_key(provider, profile.credential_key_names)` and returns an error if `None`. With `credential_key_names: &[]` for Ollama, does this return `None` unconditionally? If so, the server will reject any Ollama provider. Resolution options: (a) store the dummy `"ollama"` credential under `OPENAI_API_KEY` in the blueprint and add `"OPENAI_API_KEY"` to `OLLAMA_PROFILE.credential_key_names`, or (b) modify `find_provider_api_key` to treat an empty key list as "no auth required" and return `Some("")`. Check `openshell-server/src/inference.rs` around `find_provider_api_key` before writing code.

2. **Base policy LAN egress**: Does the sandbox `openclaw-sandbox.yaml` base policy already allow arbitrary LAN egress (which would cover `ai1.lab:11434`), or is the Ollama policy addition required even for a local network endpoint? Check `nemoclaw-blueprint/policies/openclaw-sandbox.yaml`.

3. **Policy addition profile scoping**: What is the correct syntax for scoping a policy addition to a specific blueprint profile? Verify against existing `nim_service` addition in `blueprint.yaml` - if profile scoping is not supported, the Ollama policy addition may apply to all profiles (acceptable but non-ideal).

4. **Cold start / validation timeout**: The router's `verify_backend_endpoint()` sends a probe request with an implicit timeout. Ollama can take 5–30+ seconds to load a model on cold start. This will cause the validation probe to fail if the model isn't already loaded. Decide: (a) skip validation for Ollama provider type (like the `isLocalEndpoint` path in NemoClaw onboarding), or (b) call `/api/tags` first to check server health without triggering a model load. This matters in both NemoClaw onboarding (`validate.ts`) and the OpenShell router's backend validation.

---

## Security Scan — Accepted False Positives

The following findings from `scripts/security_scan.sh` are accepted false positives in upstream code. Human-authorized to ignore. Do not replace or redact these.

| File | Match | Reason |
|---|---|---|
| `src/OpenShell/crates/openshell-router/src/config.rs:255` | `api_key: "sk-super-secret-key-12345"` | Fake key in a unit test fixture; asserted on in the same test |
| `src/NemoClaw/nemoclaw/src/commands/onboard.ts:275,278` | `requiresApiKey`, `apiKey =` | Variable name matches; no secret value present |
| `src/NemoClaw/nemoclaw/dist/commands/onboard.js:230,232` | Same as above | Transpiled output of the above |
| `src/OpenShell/crates/openshell-cli/src/edge_tunnel.rs:82` | `edge_token: edge_token.to_string()` | Struct field assignment from parameter; no secret value |
| `src/OpenShell/crates/openshell-server/tests/auth_endpoint_integration.rs:224` | `"eyJhbGciOiJSUzI1NiJ9.test-payload"` | Fake JWT in a test; payload is literally "test-payload" |
| `src/OpenShell/crates/openshell-bootstrap/src/lib.rs:264` | `let registry_token = options.registry_token` | Variable name match; no secret value |
| `src/NemoClaw/bin/nemoclaw.js:112` | `process.env.GITHUB_TOKEN` | Reads from env var; not a hardcoded secret |
| `src/NemoClaw/scripts/telegram-bridge.js:22` | `process.env.TELEGRAM_BOT_TOKEN` | Reads from env var; not a hardcoded secret |

Also: run trufflehog with `--no-update` to avoid a permissions error on the self-updater.
Run trufflehog with `--exclude-paths secrets.env` (or equivalent) to skip the gitignored secrets file; finding a verified token there is expected by design.

---

## Project-Specific Coding Rules

These supplement the DOA defaults and are specific to this codebase:

- **Rust**: no `unwrap()` in non-test code without a comment explaining why a panic is acceptable (existing crate convention)
- **TypeScript**: no `any` types - use `unknown` and narrow explicitly
- **Python**: type-annotated function signatures; no `shell=True` in `subprocess` calls (existing `runner.py` convention)
