# CLAUDE.md

Guidance for Claude Code (and other AI agents) working in this repository.

## What this repo is

**Public** engineering standards for building WordPress themes and plugins, published by Gorilla DevOps. It is **documentation only** - no application code, no build step required. Anyone may read, use, and adapt it (see `LICENSE`: MIT for code samples, CC BY 4.0 for the prose).

## This repo is public

Everything here is world-readable. Do **not** add:

- Client names, project names, or any client-identifying detail
- Server names, hostnames, credentials, tokens, or internal infrastructure references
- Internal commercial details, or proprietary implementation specifics (keep standards generic - describe principles, not internal mechanisms)

If in doubt, leave it out.

## Conventions

- **Filenames:** lowercase with hyphens (`git-workflow.md`). Preserve acronym case where it reads better (e.g. `README.md`, `LICENSE`, `CLAUDE.md`, `CONTRIBUTING.md`).
- **Tone:** concise, practical, example-driven. Explain *why* a rule exists, not just the rule.
- **No em dashes** - use regular dashes or rephrase.
- **Code samples** follow the very standards this repo documents (WordPress Coding Standards, `gd_` function prefix, PHPDoc, escaping/sanitizing).
- Keep `docs/` pages focused on one topic each; link between them rather than repeating.

## Commit messages

Follow this repo's own [Conventional Commits](docs/git-workflow.md) format:

```
<type>(<scope>): <short description>
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`. Most changes here are `docs:`.

**Never** include AI attribution in commits - no `Co-Authored-By: Claude`, no "Generated with Claude Code", no reference to AI assistance. Commits must read as normal human-authored commits. Never commit without explicit human authorization.

## Optional: publishing as a site

The `docs/` layout is MkDocs-ready. If a docs site is added later, the build output (`site/`) is already git-ignored. There is no required build today.
