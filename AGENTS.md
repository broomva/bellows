# Bellows

Instructions for every agent, human or AI, working in this repository: what it is, what must stay
true, and how to land a change. The control-systems metalayer is in [METALAYER.md](METALAYER.md).

## What this repo is

**Bellows** is a Rust open-source agent-harness framework. It is the
clean-room Rust expression of the architectural primitives that
[Flue](https://flueframework.com/) (Fred K. Schott, withastro org,
Apache-2.0) defines for TypeScript.

This repo is **separate from `core/life/`**. Bellows takes **no
dependencies** on Life crates (`arcan`, `praxis`, `lago`, `anima`,
`autonomic`, etc). The two are siblings under `core/` that share Rust
conventions but no code.

## Invariants (do not violate)

1. **`bellows-core` has no implementation dependencies.** It depends on
   `serde`, `async-trait`, `thiserror`, `ulid`, `tracing`, and `futures`.
   Nothing else. No I/O, no HTTP, no async-runtime initialization, no
   Markdown parsing.

2. **No Life dependencies, ever.** Bellows must compile against an
   empty `~/broomva/core/life/`. If you need a feature that exists in a
   Life crate, copy the *idea* not the code.

3. **`Role` overlays are never persisted.** They are applied at
   `ModelRequest` build time. Inserting a role into `Session.history`
   is a bug — the role-merge precedence (`call > session > agent`)
   becomes meaningless if roles get baked into history.

4. **The deterministic / autonomous boundary lives in `Step`.** Code
   above `ctx.step(...).await` is deterministic; code inside `Step::run`
   is the only place the model+tool loop runs. Workflow tests should
   assert this by mocking `ModelProvider` and verifying that `execute`
   produces identical traces with identical inputs.

5. **Sandbox honesty.** The default `bellows-sandbox-local` provides
   subprocess isolation only — no namespaces, no containers. Docs must
   say so out loud. Never claim isolation we don't actually provide.

## How to extend things

| Adding... | Lives in | Tests in |
|---|---|---|
| A new tool | `bellows-tool` (built-in) or a downstream crate | unit tests in the tool crate |
| A new sandbox | `bellows-sandbox-<name>` (sibling crate) | unit + integration tests in that crate |
| A new model provider | `bellows-model` (or a feature-gated module of it) | wiremock-based contract tests |
| A new skill format | `bellows-skill` | snapshot tests via `insta` |
| A new server route | `bellows-server` | axum integration tests |
| A breaking change to `bellows-core` | requires a major version bump + CHANGELOG entry |

## Conventions

- **Rust 2024 edition, MSRV 1.85.** Pinned in `rust-toolchain.toml`.
- **No `unwrap()`, no `expect()`, no `panic!()`** in non-test code. Workspace
  `clippy` lints deny these. Use `BellowsError::*` variants.
- **No emojis in source files** (LLM-friendly diffs, no Unicode surprises).
- **Use `tracing::info_span!` everywhere a span boundary is conceptually
  meaningful.** Especially `Step::run` and `Tool::invoke`.
- **`async_trait` only.** When `async fn in trait` becomes stable enough
  for our MSRV, we'll migrate workspace-wide.
- **Snapshot tests via `insta`** for skill parsing, model-request
  rendering, and tool schemas — outputs that need stability.
- **Workspace lints are mandatory.** `pedantic`, `nursery`, `cargo`
  warned; `unwrap_used`, `expect_used`, `panic`, `dbg_macro` denied.

## Don't

- Do not add a Life crate dependency.
- Do not introduce a runtime dep that isn't already in `Cargo.toml`'s
  `[workspace.dependencies]` without updating `docs/DEPENDENCY-CHAIN.md`
  and adding to `deny.toml` if needed.
- Do not bypass the role-merge precedence rule (`call > session > agent`).
- Do not put logic in `bellows-core`. Contract crate, contract only.
- Do not silently widen the threat model. Sandbox honesty is a value.

## Workflow boundaries

Every change should fit one of three buckets:

| Bucket | What | Gate |
|---|---|---|
| **Contract** | edits `bellows-core` traits/types | requires major-version bump if breaking; design doc reviewed; CHANGELOG entry |
| **Implementation** | edits a non-core crate body | unit tests added/updated; clippy clean; no widening of public API without note |
| **Infrastructure** | governance files, CI, docs, schemas | docs must stay coherent; cross-references kept in sync |

## Working rules

1. **Read the kernel contract first.** Any change to a non-core crate
   should start by checking what `bellows-core` already exposes. Most
   changes should not require a contract change.

2. **Local checks before push.**
   ```bash
   cargo check --workspace
   cargo test  --workspace --all-features
   cargo clippy --workspace --all-targets -- -D warnings
   cargo fmt --all -- --check
   ```
   Also useful: `cargo fmt --all` to format, `cargo deny check` for licences and advisories.

3. **Conversation history is context.** Prior session logs are bridged
   into `docs/conversations/` (once `knowledge-graph-memory` is wired
   here). Scan them before re-solving a problem.

4. **No silent error swallowing.** Errors must propagate as
   `BellowsError::*` or be logged with `tracing::warn!` / `tracing::error!`
   at the seam where they are absorbed.

5. **Sandbox claims must be true.** When you ship a sandbox connector
   with isolation properties, the docstring on the impl must specify
   what is and is not enforced. We grade ourselves on `docs/SANDBOX-POSTURE.md`.

6. **No Life dependency.** Bellows compiles against an empty Life
   workspace by design.

## Gates (control metalayer)

The control kernel installer dropped baseline gate definitions in
[METALAYER.md](METALAYER.md). For the v0.1 → v0.2 cadence, the active
gates are:

| Gate | Trigger | Blocks |
|---|---|---|
| **G1: Build** | every push | `cargo check --workspace` must pass |
| **G2: Test** | every PR | `cargo test --workspace` must pass |
| **G3: Lint** | every PR | `cargo clippy -- -D warnings` must pass |
| **G4: Contract delta** | edits to `bellows-core` | requires CHANGELOG entry + reviewer |
| **G5: License** | every PR with new deps | `cargo deny check licenses` must pass |
| **G6: Doc coherence** | edits to ARCHITECTURE.md / DEPENDENCY-CHAIN.md | cross-refs verified manually |

Future gates (post-v0.2): supply-chain audit (`cargo deny check advisories`),
binary-size budget on `bellows-cli`, MSRV check via `cargo msrv`.

## Branch conventions

- `main` is always green.
- Feature branches: `feat/<short-slug>` or `fix/<short-slug>`.
- One PR per concept. Squash-merge with a Conventional Commit message.

## Commit conventions

- **One concept per commit.** No drive-by formatting in feature commits.
- **Conventional Commits** prefix: `feat(scope):`, `fix(scope):`, `docs:`, `refactor:`, `test:`, `chore:`.
- **Reference the affected crate** in the scope: `feat(runtime): wire role merge`.

## Asking for review

Open the PR with:

1. **What changed** — one paragraph.
2. **Why** — link to the doc, ticket, or conversation that motivated it.
3. **Risk** — what breaks if this is wrong, and what's the rollback.
4. **Tests** — the cases the change covers.

For contract changes (`bellows-core`), include a *migration note* even
if the change is technically backward-compatible — future-you will thank
present-you.

## Releasing

v0.x releases: tag, publish each crate to crates.io in dependency order
(`bellows-core` first, then siblings, then `bellows-cli` last). Use
`cargo publish --dry-run` against every crate first.

v1.0 requires:
- The full `Step::run` autonomous loop wired (currently scaffolded only)
- Anthropic + OpenAI providers shipping in `bellows-model`
- `bellows build` producing real `dist/<name>/bellows-<name>` artifacts
- `bellows-sandbox-docker` shipped at minimum
- 100% workspace clippy clean with `pedantic` + `nursery`
- The Roadmap's v1.0 checklist all green

## When you need to consult prior decisions

- **Why is X this way?** → `docs/ARCHITECTURE.md` and the `docs/conversations/`
  bridge (when wired). The repo's design is intentionally documented.
- **Why this dependency?** → `docs/DEPENDENCY-CHAIN.md`.
- **Why no Life dep?** → invariant 2 above and `README.md`.
- **What does v0.2 add?** → `docs/ROADMAP.md`.
