# Log

Append-only record of ingests, queries, lint passes, and structural maintenance.

## [2026-05-29] setup | Initial vault structure

- Added repository ignore rules, text normalization, LLM operating rules, raw source folders, and initial wiki index files.
- No lore sources have been ingested yet.

## [2026-05-29] ingest | UESP Lore:Planemeld

- Ingested `raw/Lore/Planemeld.md` as the first Planemeld-axis source.
- Treated `raw/Online/Planemeld.md` as a redirect to the Lore source and included it in the processed bundle.
- Created [[UESP - Lore - Planemeld]], [[The Planemeld]], and initial stubs for core linked entities.
- Noted that the current synthesis is based on a UESP community-reference page and needs later ESO in-game source verification.

## [2026-05-29] ingest | UESP Lore:Soulburst

- Ingested `raw/Lore/Soulburst.md`.
- Expanded [[Soulburst]] from stub to partial event page.
- Updated [[The Planemeld]] and [[Mannimarco]] with Soulburst-specific details.
- Created initial stubs for [[Varen Aquilarios]], [[Akatosh]], [[Dragonfires]], [[Nirn]], [[Oblivion]], [[Imperial City]], [[Mages Guild]], [[Elder Council]], and [[Red Diamond Guardians]].

## [2026-05-29] ingest | UESP Lore:Dark Anchors

- Ingested `raw/Lore/Dark Anchors.md`.
- Treated `raw/Lore/Dark Anchor.md` as a redirect to the plural Lore source and included it in the processed bundle.
- Expanded [[Dark Anchors]] from stub to partial concept page.
- Updated [[The Planemeld]], [[The Great Shackle]], [[Planar Vortex]], and [[Coldharbour]] with Dark Anchor construction, power-source, and Great Shackle details.
- Created initial stubs for [[Black Forge]], [[Tyranite Calx]], [[Shattered Void]], [[Soul Shriven]], [[Vanus Galerion]], [[Daedra]], and [[Hollow City]].

## [2026-05-29] lint | First Planemeld-axis pass

- Checked wiki links after the first three ingests: Planemeld, Soulburst, and Dark Anchors.
- Added missing stubs for [[God of Schemes]], [[Molag Kena]], and [[Oblivion Crisis]].
- Added [[UESP - Lore - Dark Anchors]] to the source-note index.
- Confirmed the processed queue contains the first three source bundles and that community-reference caveats are present.

## [2026-05-29] ingest | UESP Lore:Molag Bal

- Ingested `raw/Lore/Molag Bal.md`.
- Expanded [[Molag Bal]] from stub to partial person page.
- Updated [[Coldharbour]], [[Meridia]], and [[Daedra]] with Molag Bal-specific context.
- Created initial stubs for [[Daedric Princes]], [[Vampires]], [[Lamae Bal]], [[House of Troubles]], [[Xivkyn]], [[Coldharbour Elite Guard]], [[Heart's Grief]], [[Mace of Molag Bal]], [[Arkay]], and [[Boethiah]].
- Left `raw/Online/Molag Bal.md` for a later quest-event/gameplay-focused ingest.
