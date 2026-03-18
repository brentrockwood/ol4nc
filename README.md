# ol4nc — Ollama Support for NemoClaw + OpenShell

Adds first-class Ollama provider support to the NVIDIA NemoClaw + OpenShell stack. The goal is a clean, production-quality implementation suitable for upstream PRs to both repositories.

## What This Does

- **OpenShell** (`brentrockwood/OpenShell`): adds an `ollama` inference provider type with the correct protocol profile and provider registry entry
- **NemoClaw** (`brentrockwood/NemoClaw`): removes the experimental gate on Ollama onboarding, adds remote URL support, and wires up the blueprint + egress policy

## Requirements

- Rust (stable, via `rustup`)
- Node.js 20+ (via `nvm`)
- `cargo`, `cargo clippy`, `cargo fmt`
- `npm`, `npx` (eslint, prettier, vitest available as project dev deps)
- `gh` (GitHub CLI, authenticated)
- Ollama available at `OLLAMA_BASE_URL` (default: `http://localhost:11434`)

## Setup

### 1. Clone this repo and enter the devcontainer

The devcontainer includes Rust and Node. On first start, nvm and `OLLAMA_BASE_URL` are configured in `~/.zshrc`.

### 2. Clone the forks

```bash
gh repo clone brentrockwood/OpenShell src/OpenShell
gh repo clone brentrockwood/NemoClaw src/NemoClaw
```

### 3. Verify baselines

**OpenShell:**
```bash
cd src/OpenShell
cargo build
cargo test --lib --jobs 2
cargo clippy -- -D warnings
cargo fmt --check
```

**NemoClaw:**
```bash
cd src/NemoClaw/nemoclaw
npm install
npm test
npx eslint .
npx prettier --check .
```

## Project Structure

```
ol4nc/
├── src/
│   ├── OpenShell/          # brentrockwood/OpenShell fork (Rust)
│   └── NemoClaw/           # brentrockwood/NemoClaw fork (TypeScript + YAML)
├── project/
│   ├── doa.md              # Development Operating Agreement
│   ├── project.md          # Implementation plan (write-locked)
│   ├── context.md          # Session work log
│   └── scripts/            # Context management utilities
└── secrets.env.example     # Secret config template
```

## Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `OLLAMA_BASE_URL` | `http://localhost:11434` | Ollama endpoint for onboarding and tests |

## Upstream Observations

Issues noted in the upstream NVIDIA codebases during development. Not introduced by this project. Flagged here for reference and inclusion in PR descriptions.

### NemoClaw

| File | Issue | Severity | Notes |
|---|---|---|---|
| `package.json` (root) | `openclaw@2026.3.11` → `@buape/carbon` → `@hono/node-server <1.19.10`: authorization bypass for static paths via encoded slashes ([GHSA-wc8c-qw6v-h7f6](https://github.com/advisories/GHSA-wc8c-qw6v-h7f6)) | High (rolled up as Critical) | Fix: bump `openclaw` to `2026.3.13`. Low practical risk — NemoClaw does not serve static files via `@hono/node-server` directly. |
| `package.json` (root) | `@aws-sdk/xml-builder@3.894.0–3.972.11` → `fast-xml-parser`: numeric entity expansion bypass, incomplete fix for CVE-2026-26278 ([GHSA-8gc5-j5rx-235r](https://github.com/advisories/GHSA-8gc5-j5rx-235r)) | High | Fix: `npm audit fix` (no `--force` needed). |
| `src/blueprint/fetch.ts` | `resolveLatestVersion` and `downloadAndCache` declared `async` but contain no `await` (`@typescript-eslint/require-await`) | Lint error | Both are unimplemented stubs with `// Future:` comments. Remove `async` or add a lint-disable comment once implemented. |
| `src/commands/logs.ts:54` | Arrow function shorthand returning `void` (`@typescript-eslint/no-confusing-void-expression`) | Lint error | Change `() => resolve()` to `() => { resolve(); }`. |

### OpenShell

| File | Issue | Severity | Notes |
|---|---|---|---|
| `crates/openshell-core/src/` | 7x `clippy::doc_markdown`: `OpenShell` and `OpenShell` components should be backtick-quoted in doc comments | Lint error | Pre-existing in `lib.rs`, `config.rs`, `error.rs`. |
| `crates/openshell-core/src/` | `clippy::collapsible_if`, `clippy::option_if_let_else`, `clippy::let_else` (3 instances) | Lint error | Minor style issues in upstream code. |
| `crates/openshell-sandbox/src/` | `unsafe` block warnings in `netns.rs` and `seccomp.rs`; `private_interfaces` warning in `proxy.rs` | Build warning | Pre-existing. Intentional `unsafe` for Linux syscalls. |
