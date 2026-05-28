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

## [2026-05-29] ingest | UESP Lore:Mannimarco

- Ingested `raw/Lore/Mannimarco.md`.
- Expanded [[Mannimarco]] from stub to partial person page.
- Updated [[Worm Cult]], [[Vanus Galerion]], [[Mages Guild]], and [[Arkay]] with Mannimarco-specific context.
- Created initial stubs for [[Necromancy]], [[Psijic Order]], [[Necromancer's Moon]], [[Black Soul Gems]], [[Soul Gems]], [[Artaeum]], [[Sancre Tor]], and [[Shadow of Sancre Tor]].
- Left `raw/Lore/Mannimarco, King of Worms.md` and `raw/Online/Mannimarco.md` for later dedicated ingests.

## [2026-05-29] ingest | UESP Lore:Coldharbour

- Ingested `raw/Lore/Coldharbour.md`.
- Expanded [[Coldharbour]] with geography, Planemeld role, security, and notable places.
- Updated [[Hollow City]] and [[Soul Shriven]] with Coldharbour-specific context.
- Created initial stubs for [[Azure Plasm]], [[The Wailing Prison]], [[Castle of the Worm]], [[The Endless Stair]], [[The Lightless Oubliette]], [[Village of the Lost]], [[Mortuum Vivicus]], [[Vastarie]], and [[Fighters Guild]].
- Left `raw/Online/Coldharbour.md` for a later zone/gameplay-focused ingest.

## [2026-05-29] ingest | UESP Lore:Five Companions

- Ingested `raw/Lore/Five Companions.md`.
- Expanded [[Five Companions]] with member roles, Amulet of Kings search, and immediate Soulburst aftermath.
- Updated [[Varen Aquilarios]] with Five Companions-specific motivation and leadership context.
- Created initial stubs for [[Lyris Titanborn]], [[Sai Sahan]], [[Abnur Tharn]], [[Interregnum]], [[Dragonborn]], [[Dragonguard]], [[Cyrodiil]], [[Mundus]], and [[Clivia Tharn]].
- Left `raw/Online/The Five Companions.md` and `raw/Online/Five Companions Tome.md` for later dedicated ingests.

## [2026-05-29] lint | Post-Five Companions pass

- Checked wiki links against existing page filenames; no missing linked pages found.
- Checked source-note pages against [[index]] entries; no missing source-note index entries found.
- Checked processed source paths in source-note frontmatter; no missing processed files found.
- Checked encyclopedia pages outside `wiki/source-notes/` for `## Sources` sections; no missing sections found.

## [2026-05-29] ingest | UESP Lore:Amulet of Kings

- Ingested `raw/Lore/Amulet of Kings.md`.
- Expanded [[Amulet of Kings]] from stub to partial concept page, emphasizing ESO Second Era usage while separating broader TES context.
- Updated [[Dragonfires]], [[Dragonborn]], [[White-Gold Tower]], [[Soul Gems]], [[Soulburst]], [[Red Diamond Guardians]], [[God of Schemes]], [[The Vestige]], [[Akatosh]], [[Abnur Tharn]], [[Sai Sahan]], [[Lyris Titanborn]], [[Mannimarco]], and [[Molag Bal]].
- Created initial stubs for [[Chim-el Adabal]], [[Liminal Barriers]], [[Temple of the One]], [[Towers]], [[Aedra]], [[Alessia]], [[Aurbis]], [[Martin Septim]], [[Mehrunes Dagon]], [[Tiber Septim]], and [[Tamriel]].
- Left `raw/Online/Amulet of Kings.md` for a later game-specific ingest.

## [2026-05-29] ingest | UESP Lore:Dragonfires

- Ingested `raw/Lore/Dragonfires.md`.
- Expanded [[Dragonfires]] from stub to partial concept page, separating ESO Second Era mechanics from Third Era broader context.
- Updated [[Liminal Barriers]], [[Temple of the One]], [[Akatosh]], [[The Vestige]], [[Molag Bal]], [[Molag Kena]], [[Tiber Septim]], [[Martin Septim]], [[Mehrunes Dagon]], [[Oblivion Crisis]], and [[The Planemeld]].
- Created initial stubs for [[Sublime Brazier]], [[Dragonfire Cathedral]], [[Drake of Blades]], and [[Malivus]].
- Left `raw/Online/The Sublime Brazier.md` and direct Drake of Blades dialogue sources for later dedicated ingests.

## [2026-05-29] ingest | UESP Lore:Worm Cult

- Ingested `raw/Lore/Worm Cult.md` as a redirect source.
- Confirmed UESP redirects `Lore:Worm Cult` to `Lore:Order of the Black Worm`.
- Updated [[Worm Cult]] sources with the redirect source note.
- Left `raw/Lore/Order of the Black Worm.md` for the dedicated faction-history ingest.

## [2026-05-29] ingest | UESP Lore:Order of the Black Worm

- Ingested `raw/Lore/Order of the Black Worm.md`.
- Expanded [[Worm Cult]] with naming, organization, Planemeld-era political cover, Arcane University control, and broader TES afterlife of the cult.
- Updated [[Mannimarco]], [[Mages Guild]], [[Necromancy]], [[Black Soul Gems]], [[Necromancer's Moon]], [[Vanus Galerion]], [[Clivia Tharn]], [[Abnur Tharn]], [[Soulburst]], [[Three Banners War]], [[Soul Gems]], and [[Molag Bal]].
- Created initial stub for [[Arcane University]].
- Kept Imperial Simulacrum, Warp in the West, Sload/Thras, and later Iliac Bay details as broader context to be expanded by dedicated sources.

## [2026-05-29] ingest | UESP Lore:Varen Aquilarios

- Ingested `raw/Lore/Varen Aquilarios.md`.
- Expanded [[Varen Aquilarios]] from stub to partial person page, covering rebellion, emperor claim, Soulburst, Prophet identity, Harborage role, and final sacrifice ambiguity.
- Updated [[Five Companions]], [[Soulburst]], [[The Planemeld]], [[The Vestige]], [[Lyris Titanborn]], [[Sai Sahan]], [[Abnur Tharn]], [[Clivia Tharn]], [[Mannimarco]], [[The Wailing Prison]], [[Castle of the Worm]], and [[God of Schemes]].
- Created initial stubs for [[Leovic]], [[Longhouse Emperors]], [[Chorrol]], [[Kvatch]], [[Colovian Revolt]], [[Cult of the Ancestor Moth]], [[Elder Scrolls]], [[The Harborage]], [[Halls of Torment]], [[Foundry of Woe]], [[Valley of Blades]], and [[Aetherius]].
- Preserved uncertainty around Varen's final sacrifice/death because ESO main quest choice affects the outcome.

## [2026-05-29] ingest | UESP Lore:Lyris Titanborn

- Ingested `raw/Lore/Lyris Titanborn.md`.
- Expanded [[Lyris Titanborn]] from stub to partial person page, covering origin, Varen bodyguard role, Coldharbour imprisonment, Prophet rescue, Sai relationship, sacrifice ambiguity, and later Skyrim context.
- Updated [[Five Companions]], [[Varen Aquilarios]], [[The Vestige]], [[Sai Sahan]], [[Soul Shriven]], [[Coldharbour]], [[God of Schemes]], and [[Foundry of Woe]].
- Created initial stubs for [[Nord]], [[Giants]], [[Imperial Legion]], [[Skyrim]], [[Sovngarde]], and [[Jorunn]].
- Preserved uncertainty around Lyris's possible sacrifice because ESO main quest choice affects the outcome.

## [2026-05-29] ingest | UESP Lore:Sai Sahan

- Ingested `raw/Lore/Sai Sahan.md`.
- Expanded [[Sai Sahan]] from stub to partial person page, covering Redguard/Yokudan lineage, Dragonguard captain role, Leyawiin liberation, Amulet hiding, Halls of Torment imprisonment, Valley of Blades recovery path, Lyris relationship, and sacrifice ambiguity.
- Updated [[Dragonguard]], [[Valley of Blades]], [[Halls of Torment]], [[Lyris Titanborn]], [[Five Companions]], [[God of Schemes]], [[Amulet of Kings]], [[The Vestige]], and [[Colovian Revolt]].
- Created initial stubs for [[Redguard]], [[Bangkorai]], [[Hammerfell]], [[Leyawiin]], [[Bruma]], [[Leki]], [[Yokuda]], [[Sword-singing]], and [[Kasura]].
- Treated Dragonhold/Elsweyr references as later broader ESO context because the UESP source itself is marked incomplete for those quests.

## [2026-05-29] ingest | UESP Lore:Abnur Tharn

- Ingested `raw/Lore/Abnur Tharn.md`.
- Expanded [[Abnur Tharn]] from stub to partial person page, covering Imperial offices, House Tharn role, Varen's rebellion, Soulburst aftermath, final Amulet ritual, and later Elsweyr/Dragonhold context.
- Updated [[Elder Council]], [[Clivia Tharn]], [[Five Companions]], [[Amulet of Kings]], [[God of Schemes]], [[Three Banners War]], [[The Vestige]], and [[Worm Cult]].
- Created initial stubs for [[House Tharn]], [[Nibenay]], [[Imperial Battlemage of Tamriel]], [[Wrathstone]], [[Elsweyr]], [[Dragons]], [[Khamira]], [[Euraxia Tharn]], [[Kaalgrontiid]], [[Dragonhold]], and [[Aeonstone]].
- Treated Rage of Dragons and Dragonhold material as later ESO context, with Abnur's final survival left unclear.

## [2026-05-29] lint | Post-Five Companions character pass

- Checked wiki links against existing page filenames after Varen, Lyris, Sai, and Abnur ingests; no missing linked pages found.
- Checked source-note pages against [[index]] entries; no missing source-note index entries found.
- Checked processed source paths in source-note frontmatter; no missing processed files found.
- Checked encyclopedia pages outside `wiki/source-notes/` for `## Sources` sections; no missing sections found.
