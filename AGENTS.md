# ESO LLM Wiki Operating Rules

This repository is an Obsidian-first LLM Wiki for The Elder Scrolls Online lore. The LLM maintains the wiki; the user curates sources, asks questions, and reviews direction.

## Scope

- Build a lore-centered encyclopedia, not a gameplay build guide.
- Use ESO as the primary frame of reference.
- Connect to broader Elder Scrolls lore when it clarifies ESO, but do not treat later-era facts as automatically true in the Second Era.
- Include game systems only when they matter for lore, setting, narrative, factions, places, or in-world texts.

## Source Hierarchy

Prefer sources in this order:

1. ESO in-game quests, dialogue, books, item text, environmental text, and screenshots.
2. Official ESO pages, trailers, chapter descriptions, patch notes, and developer material.
3. In-game material from other Elder Scrolls titles.
4. Community references such as UESP, used mainly for navigation and cross-checking.
5. Fan interpretation, forum posts, videos, interviews, and out-of-game texts, clearly marked as lower-confidence or external context.

Never invent citations. If a claim is not supported by the ingested sources, mark it as unsourced, tentative, or leave it out.

## Directory Roles

- `raw/`: source material. Treat as immutable.
- `raw/sources/`: clipped articles, copied text, notes from official or community sources.
- `raw/screenshots/`: in-game screenshots and visual references.
- `raw/assets/`: downloaded local media used by sources.
- `raw/processed/`: source files that have already been ingested. Preserve the source namespace when moving files here.
- `wiki/`: maintained encyclopedia.
- `wiki/source-notes/`: per-source ingest notes.
- `wiki/index.md`: content-oriented catalog of wiki pages.
- `wiki/log.md`: append-only chronological operation log.
- `wiki/overview.md`: high-level map of the encyclopedia.

## Page Naming

- Use English canonical names for page filenames and Obsidian links.
- Write page bodies primarily in Korean.
- Put Korean names, alternate spellings, and aliases in frontmatter.
- Prefer singular canonical page names, for example `Molag Bal.md`, `The Planemeld.md`, and `Psijic Order.md`.

## Standard Frontmatter

Use only fields that are meaningful for the page.

```yaml
---
type: person | place | faction | event | concept | text | quest | source-note
name:
aliases: []
era:
appears_in: []
related: []
status: stub | partial | developed
source_priority: eso-first
last_updated:
---
```

## Standard Page Sections

Adapt sections to the page type, but prefer this order:

```markdown
# Page Name

## Summary

## ESO Context

## Broader TES Context

## Chronology

## Related People / Places / Factions

## Interpretive Issues

## Sources
```

Do not force every section onto every page. Stubs can be short.

## Ingest Workflow

When ingesting a new source:

1. Read the source from `raw/`.
2. Create a source note under `wiki/source-notes/`.
3. Identify affected people, places, factions, events, concepts, texts, and quests.
4. Create missing pages as stubs when useful.
5. Update existing pages conservatively, preserving uncertainty and source boundaries.
6. Add Obsidian links for important entities and concepts.
7. Update `wiki/index.md`.
8. Append one entry to `wiki/log.md`.
9. Move processed raw source files to `raw/processed/`, preserving enough path context to distinguish source namespaces such as `Lore` and `Online`.
10. Commit the ingest as a single Git commit when the user has asked for source-by-source commits.

When a raw file is only a redirect to another raw source, process it in the same ingest batch as the target source and move both files to `raw/processed/`.

## Commit Workflow

- Prefer one commit per ingested source or tightly related source bundle.
- Do not stage unrelated raw files just because they are present in the vault.
- Include updated wiki pages, source notes, index/log changes, and processed-source moves in the same commit.
- Use clear commit messages, for example `Ingest UESP Planemeld source`.

## Query Workflow

When answering lore questions:

1. Search `wiki/index.md` first.
2. Read relevant wiki pages before answering.
3. Use raw sources only when the wiki is insufficient or the user asks for source-level checking.
4. Distinguish ESO facts, broader TES context, and interpretation.
5. If the answer is valuable as persistent knowledge, offer to file it into `wiki/`.

## Lint Workflow

Periodically check for:

- Pages without sources.
- Claims that confuse ESO's Second Era frame with later TES eras.
- Duplicate or inconsistent page names.
- Missing inbound or outbound links.
- Important mentioned entities without pages.
- Contradictions between sources.
- Stale source notes or index entries.

Record lint passes in `wiki/log.md`.
