# ESO LLM Wiki

An Obsidian-first, LLM-maintained lore encyclopedia for The Elder Scrolls Online, with broader Elder Scrolls context where it helps explain ESO.

The repository is organized around three layers:

- `raw/`: immutable source material curated by the user.
- `wiki/`: generated and maintained encyclopedia pages.
- `AGENTS.md`: operating rules for LLM agents working in this vault.

The wiki is ESO-first and TES-aware. ESO sources are the primary basis for encyclopedia claims, while other Elder Scrolls games and out-of-game material are used as contextual support only when clearly marked.

## Core Workflow

1. Add sources to `raw/sources/` or related raw folders.
2. Ask the LLM to ingest the source.
3. The LLM creates or updates pages under `wiki/`, updates `wiki/index.md`, and appends to `wiki/log.md`.
4. Ask questions against the wiki. Valuable answers can be filed back into `wiki/`.
5. Periodically run a lint pass to find stale claims, weak sourcing, missing links, orphan pages, and contradictions.

## Git Notes

The vault tracks reusable Obsidian settings but ignores local workspace state, IDE files, secrets, tool state, and generated exports. Large binaries such as PDFs and images can be stored in `raw/`, but Git LFS may be preferable if the archive grows large.
