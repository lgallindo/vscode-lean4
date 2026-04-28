 # AGENTS.md — vscode-lean4 Agent Instructions

This file provides conventions, rules, and context for AI agents (Copilot, Claude, etc.) working in the **vscode-lean4** monorepo.

---

## ROADMAP Recitation Rule

**After your first message in any session on this repository, recite the full contents of [ROADMAP.md](ROADMAP.md) to the user.**
**Repeat this recitation every 5 messages thereafter** (i.e., at messages 1, 6, 11, 16, …).

---

## Repository Structure

This is a **Lerna monorepo** with npm workspaces and 5 independent packages:

| Package | Purpose |
|---|---|
| `vscode-lean4/` | VS Code extension entry point, LSP client, project management |
| `lean4-infoview/` | React infoview WebView panel (no VS Code dependency) |
| `lean4-infoview-api/` | Shared TypeScript types/interfaces for editor↔infoview RPC |
| `lean4-unicode-input/` | Unicode abbreviation engine (no VS Code dependency) |
| `lean4-unicode-input-component/` | React wrapper for unicode-input |

---

## Build Commands

```bash
# Install all dependencies (from repo root)
npm install

# Build all packages (production)
npm run build

# Build all packages (development, inline source maps)
npm run build:dev

# Watch mode for development
npm run watch

# Watch mode including test compilation
npm run watchTest

# Lint all TypeScript/TSX files
npm run lint

# Package the extension as .vsix (from vscode-lean4/)
cd vscode-lean4 && npm run package
```

> **Never use `pip`, `poetry`, `conda`, or other package managers. Use `npm` / `npm workspaces` only.**

---

## Key Conventions

### Code Style
- TypeScript throughout; ESLint 8 + TypeScript ESLint enforced
- Prettier 3.2.5 with organize-imports plugin; formatting auto-applied via Husky + lint-staged on commit
- All major components implement `Disposable`; push to `context.subscriptions[]` for cleanup
- Use `EventEmitter` for cross-component communication (not shared mutable state)

### Configuration
- All VS Code settings accessed via typed getters in [vscode-lean4/src/config.ts](vscode-lean4/src/config.ts)
- Do not read `workspace.getConfiguration()` directly outside `config.ts`

### URI Handling
- Use the `ExtUri` abstraction in [vscode-lean4/src/utils/exturi.ts](vscode-lean4/src/utils/exturi.ts) for URI manipulation
- Do not concatenate URI strings directly

### Error Handling
- Wrap async entry points with `displayInternalErrorsIn()` from [internalErrors.ts](vscode-lean4/src/utils/internalErrors.ts)
- Do not let unhandled promise rejections go silently

### LSP
- Each workspace folder has exactly one `LeanClient` instance managed by `LeanClientProvider`
- Server process: `lake serve --stdin` spawned per folder
- LSP extensions use `$/lean/rpc/*` namespace

### Infoview RPC
- Editor↔infoview communication goes through `Rpc` in [vscode-lean4/src/rpc.ts](vscode-lean4/src/rpc.ts)
- RPC method signatures defined in [lean4-infoview-api/src/infoviewApi.ts](lean4-infoview-api/src/infoviewApi.ts)
- Do not `postMessage` directly; always go through the `Rpc` abstraction

### Tests
- Integration tests only (no unit tests for utils currently)
- Tests require `leanprover/lean4:nightly`, `leanprover/lean4:stable`, and `default` elan toolchain
- Set `LEAN4_TEST_FOLDER` env var to run a single suite: `bootstrap`, `info`, `simple`, `restarts`, `multi`, `lakefileTomlSchema`
- **Do not run tests locally unless the toolchains are installed**; tests run in CI

---

## Git Conventions

- Branch naming: `feature/<name>`, `fix/<name>`, `release/<version>` (git flow convention)
- Commit format: `type(scope): imperative summary` (Antigravity format)
  - Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `build`
- Never amend published commits; never force-push to `master`
- The `package-lock.json` is regenerated on `npm install`; do not manually edit it
- **BLOCKING RULE — `git checkout` and `git reset --hard`**: Before executing any `git checkout` (branch switch or file restore) or `git reset --hard`, you MUST first present the user with: (1) the exact command to be run, (2) what state will be lost or changed, and (3) explicitly request authorization. Do NOT proceed without affirmative confirmation.

---

## Security Notes

- Treat `.env`, elan toolchain paths, tokens, and LSP server process args as sensitive
- Do not log user file contents or LSP message bodies at INFO level
- Extension uses `vscode.ExtensionContext.secrets` for any stored credentials

---

## Known Fragile Areas (See ROADMAP.md for improvement plans)

1. **RPC bindings** — manually maintained in `lean4-infoview-api/src/rpcApi.ts`; can drift from the Lean server
2. **Build coupling** — `lean4-infoview/dist` is copied into `vscode-lean4/dist` via `CopyPlugin`; infoview must be built first
3. **`string-replace-loader`** — prevents Webpack from rewriting dynamic `import()` in infoview loader; fragile
4. **Path setup** — Elan and dependency paths are manually injected into the extension process `PATH`
