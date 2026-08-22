# Contributing to refhub-mcp

This repo is an experimental MCP integration surface. Confirm scope before building here; most current agent work belongs in `refhub-skill`, `refhub-cli`, or the backend API.

## Brand, style, and identity

This repo is experimental, but public docs and examples still follow RefHub identity. Use `refhub-style-guide/refhub-identity.md` for naming, copy, examples, and README wording; do not invent a separate MCP brand voice.

Core rules:

- Prefer concise, practical wording over marketing copy.
- Preserve lowercase, `//` comment-style headings, snake_case labels, and monospace conventions where the repo surface already uses them.
- Keep examples concrete and operational: vaults, papers, tags, relations, PDFs, exports, agents, and API keys.
- Do not introduce a one-off visual, copy, naming, or interaction style for a single feature.

## Existing conventions

Read `README.md` before changing docs or runtime behavior. Confirm whether the work belongs here, in `refhub-skill`, in `refhub-cli`, or in the backend API before adding new MCP surface area.

## Scope and branch discipline

Do the work that was asked for. Do not expand this repo into a supported integration layer without an explicit product decision.

## Pull requests

Never commit directly to `main`.

Use a fresh branch from current `origin/main`:

- `fix/...` for corrections.
- `feature/...` for explicitly approved MCP functionality.
- `docs/...` for documentation-only changes.
- `chore/...` for maintenance.

Open a PR for every change.

## Verification

For docs-only changes, preview Markdown.

For MCP runtime changes, document and run the local MCP smoke test in the PR. Include the client/runtime used and the exact command.

## Changelog and semver

This repo currently has no package/release surface. If it becomes supported, add `CHANGELOG.md` using Keep a Changelog and Semantic Versioning before the first release.

Do not document private tokens, API keys, or local-only MCP endpoints in committed examples.

## Security and credentials

Never commit API keys, bearer tokens, local env files, private vault data, source-map contents, or user-specific credentials. Examples must use placeholders only.
