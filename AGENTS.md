# AGENTS.md

Canonical shared guidance for coding assistants (Claude Code, Codex, etc.) working on this repository.
`CLAUDE.md` imports this file; maintain shared instructions here rather than keeping copies in both entrypoints.

## What this is

Organization-wide GitHub profile (`profile/README.md`), shared brand assets (`profile/assets/`), and community health files for [Cefiro Labs](https://github.com/Cefiro-Labs).

## Conventions

- **Shared assets:** `profile/assets/` is referenced directly via `raw.githubusercontent.com/Cefiro-Labs/.github/main/profile/assets/...` by the organization profile and other Cefiro Labs READMEs. Do not rename or delete existing assets without updating every referencing repository.
- **Light and dark mode:** use `<picture>` with `prefers-color-scheme: dark` and `light` sources whenever a dark/light asset pair exists (`mark-dark.svg`/`mark-light.svg`, `preview-*-dark.png`/`preview-*-light.png`).
- **Unified Cefiro Labs README style:** centered `<h1 align="center">` with `96×96` mark, one-line tagline, flat (`style=flat`) badge strip, `·`-separated quick links, and clean Markdown tables.
- **Workflow:** work on a branch and open a pull request against `main`.

## How much to check

- Verify every relative link and external asset/badge URL once on the finished tree. Don't re-run passing checks unless something changed.
- For visual or layout changes to `profile/README.md` or `profile/assets/`, inspect the rendered output in both light and dark modes (or have a fresh subagent critique screenshots, capped at 1–2 rounds unless asked for more) and compare against product websites/repos to flag any mismatch.
- Do independent thinking: check findings or objections from other agents or reviewers directly against the files before acting, and don't stop work over one that doesn't hold.
- Do what was asked. When requirements change midway, keep untouched sections and assets intact unless explicitly changed. List unrelated improvements you notice at the end and leave them alone.
- Before a non-trivial task, state in a sentence or two what you plan to do, give a brief update on major steps, and note at the end anything you could not visually verify.
