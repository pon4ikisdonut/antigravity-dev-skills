# antigravity-dev-skills

Curated collection of **42 programming, engineering, architecture, testing, debugging, security, Rust, React, database, GitHub, and agent-tooling skills** for [Google Antigravity](https://antigravity.google).

## Install

Clone and copy all skills into your Antigravity global skills directory in one command:

```bash
git clone https://github.com/pon4ikisdonut/antigravity-dev-skills.git && cp -r antigravity-dev-skills/skills/* ~/.gemini/config/skills/
```

To install a single skill instead (e.g. `systematic-debugging`):

```bash
cp -r antigravity-dev-skills/skills/systematic-debugging ~/.gemini/config/skills/
```

## Layout

```text
antigravity-dev-skills/
├── .gitignore
├── README.md
└── skills/
    └── <skill-name>/
        ├── SKILL.md
        ├── LICENSE / LICENSE.txt   # when provided upstream
        ├── references/ / reference/ / resources/ / rules/
        └── scripts/ / assets/ / agents/ / examples/
```

## Included Skills (42)

### Rust & Systems Programming (15)

| Skill | Purpose | License / Attribution |
| --- | --- | --- |
| `rust` | Language-specific super-code guidelines for Rust. | CC-BY-4.0 (community) |
| `rust-async-patterns` | Async Rust with Tokio, async traits, error handling, and concurrent patterns. | MIT (Seth Hobson, Yudhi Armyndharis) |
| `rust-cargo-feature-unification` | Diagnose workspace feature unification issues and tighten Cargo feature checks. | CC-BY-4.0 (ShianMike) |
| `rust-child-stdin-eof` | Fix Rust child processes hanging on EOF after taking `ChildStdin`. | CC-BY-4.0 (ShianMike) |
| `rust-file-lock-lifetime` | Keep Rust file locks alive for the full protected operation and verify contention. | CC-BY-4.0 (ShianMike) |
| `rust-globset-path-separators` | Match direct children and recursive paths explicitly with `globset`. | CC-BY-4.0 (ShianMike) |
| `rust-migration` | Plan, implement, or audit ports to Rust with compatibility and rollback checks. | CC-BY-4.0 (ShianMike) |
| `rust-pro` | Modern Rust 1.75+ async patterns, advanced type system, and production systems code. | MIT (Seth Hobson, Yudhi Armyndharis) |
| `rust-serde-partial-updates` | Preserve omitted, `null`, and supplied fields in Serde JSON partial updates. | CC-BY-4.0 (ShianMike) |
| `rust-tokio-cancellation-safe-io` | Avoid corrupted framed I/O when retrying after Tokio `select!` or timeouts. | CC-BY-4.0 (ShianMike) |
| `rust-tokio-child-timeout-cleanup` | Clean up Tokio child processes after an elapsed wait and verify exit. | CC-BY-4.0 (ShianMike) |
| `rust-tracing-async-spans` | Prevent wrong async `tracing` spans across `.await` and spawned tasks. | CC-BY-4.0 (ShianMike) |
| `rust-tree-sitter-queries` | Debug nested Tree-sitter query captures, grammar updates, and UTF-8 offsets. | CC-BY-4.0 (ShianMike) |
| `rust-utf8-incremental-decoding` | Decode UTF-8 across byte chunks without corrupting split characters. | CC-BY-4.0 (ShianMike) |
| `systems-programming-rust-project` | Scaffold production-ready Rust project structures, modules, Cargo tooling, and tests. | MIT (Seth Hobson, Yudhi Armyndharis) |

### Engineering Workflow, Planning, Testing & Review (10)

| Skill | Purpose | License / Attribution |
| --- | --- | --- |
| `brainstorming` | Explore design options and requirements before creating features or modifying behavior. | Upstream (not specified in source) |
| `writing-plans` | Break multi-step specs and requirements into executable implementation plans. | Upstream (not specified in source) |
| `using-git-worktrees` | Isolate feature work in dedicated git worktrees before executing plans. | Upstream (not specified in source) |
| `test-driven-development` | Write failing tests first before implementing features or bugfixes. | Upstream (not specified in source) |
| `systematic-debugging` | Root-cause investigation workflow for bugs, test failures, and unexpected behavior. | Upstream (not specified in source) |
| `verification-before-completion` | Require fresh verification evidence before claiming work is done or passing. | Upstream (not specified in source) |
| `requesting-code-review` | Verify work against requirements and prepare structured code reviews. | Upstream (not specified in source) |
| `receiving-code-review` | Evaluate code review feedback rigorously before applying changes. | Upstream (not specified in source) |
| `finishing-a-development-branch` | Guide integration choices once implementation is complete and tests pass. | Upstream (not specified in source) |
| `jupyter-notebook` | Create, scaffold, or edit `.ipynb` Jupyter notebooks for experiments and tutorials. | Apache-2.0 (`LICENSE.txt`) |

### Frontend, React & Web Testing (6)

| Skill | Purpose | License / Attribution |
| --- | --- | --- |
| `react-best-practices` | React and Next.js performance optimization guidelines. | MIT (vercel) |
| `composition-patterns` | Scalable React composition patterns (compound components, context, render props). | MIT (vercel) |
| `frontend-design` | Intentional visual design and typography guidance for new or reshaped UIs. | Apache-2.0 (`LICENSE.txt`) |
| `web-design-guidelines` | Review UI code for Web Interface Guidelines, accessibility, and UX compliance. | Upstream (vercel; no license file in source) |
| `web-artifacts-builder` | Build multi-component HTML/React/Tailwind/shadcn UI artifacts. | Apache-2.0 (`LICENSE.txt`) |
| `webapp-testing` | Test local web applications with Playwright, screenshots, and browser logs. | Apache-2.0 (`LICENSE.txt`) |

### Database & Security (3)

| Skill | Purpose | License / Attribution |
| --- | --- | --- |
| `supabase-postgres-best-practices` | Postgres schema, migration, RLS, indexing, and query optimization best practices. | MIT (supabase) |
| `security-best-practices` | Language/framework security best-practice reviews (Python, JS/TS, Go). | Apache-2.0 (`LICENSE.txt`) |
| `security-threat-model` | Repository-grounded threat modeling of trust boundaries, abuse paths, and mitigations. | Apache-2.0 (`LICENSE.txt`) |

### GitHub, CLI, MCP & Agent Tooling (6)

| Skill | Purpose | License / Attribution |
| --- | --- | --- |
| `gh-address-comments` | Address review and issue comments on open GitHub PRs using `gh`. | Apache-2.0 (`LICENSE.txt`) |
| `gh-fix-ci` | Debug and fix failing GitHub Actions PR checks using `gh`. | Apache-2.0 (`LICENSE.txt`) |
| `cli-creator` | Build composable, JSON-friendly CLI tools from API docs, OpenAPI specs, or SDKs. | Apache-2.0 (`LICENSE.txt`) |
| `mcp-builder` | Design and build MCP (Model Context Protocol) servers in Python or TypeScript. | Apache-2.0 (`LICENSE.txt`) |
| `skill-creator` | Author, modify, benchmark, and evaluate agent skills. | Apache-2.0 (`LICENSE.txt`) |
| `find-skills` | Discover and install agent skills for specific tasks. | Upstream (not specified in source) |

### Technical Documentation (2)

| Skill | Purpose | License / Attribution |
| --- | --- | --- |
| `doc-coauthoring` | Structured workflow for co-authoring specs, proposals, and technical docs. | Upstream (not specified in source) |
| `writing-guidelines` | Review documentation and prose for clarity, voice, and writing guidelines. | Upstream (vercel; no license file in source) |

## Skipped Skills (9)

The following non-programming creative, office, communications, and OS-utility skills were intentionally excluded:

- `algorithmic-art` (p5.js generative art)
- `canvas-design` (static visual art posters in PNG/PDF)
- `docx` (Word document creation/editing)
- `internal-comms` (company status reports, newsletters, FAQs)
- `pdf` (PDF manipulation, forms, OCR)
- `pptx` (PowerPoint slide decks)
- `screenshot` (desktop/OS screenshot utility)
- `theme-factory` (styling themes for slides/docs/reports)
- `xlsx` (Excel/spreadsheet manipulation)

## Licensing & Attribution

This repository aggregates third-party and community skills without altering their content or license notices. Each skill remains under its own upstream license (preserved in its directory's `LICENSE` / `LICENSE.txt` or `SKILL.md` frontmatter where provided). Please review individual skill directories for exact terms before redistribution.
