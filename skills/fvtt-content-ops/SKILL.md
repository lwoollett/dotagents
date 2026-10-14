---
name: "fvtt-content-ops"
description: "Build and review Foundry VTT world content for BrokenWorld via the foundry MCP — SWADE conversion, bulk actor/journal/scene/map import"
---

# Foundry VTT content ops for fvtt.lwlt.me (rackpi2)

Use when building/importing content for the BrokenWorld campaign on Luke's Foundry VTT instance, or reviewing the world via the foundry MCP.

## Project state docs (read these first)

- **`~/vaults/lwlt/TTRPGs/BrokenWorld/TODO.md`** — the live punch list (open issues, cleanups, session-1 readiness, parked items). Vault syncs to this pi via `obsidian-sync.service` — edit here directly.
- **`~/vaults/lwlt/TTRPGs/BrokenWorld/Foundry Progress Log.md`** — chronological build log.
- Update both when completing/adding work items.

## Setup facts

- Instance: felddy/foundryvtt docker on rackpi2, https://fvtt.lwlt.me (public), core 14.369, license bound to container hostname `fvtt`.
- World: dir `broken-world` (runtime id sanitized to `brokenworld`), DB at `/srv/fvtt/data/Data/worlds/brokenworld/data/` (nested `Data/Data`).
- **Asset base = sanitized runtime dir**: upload to `/srv/fvtt/data/Data/worlds/brokenworld/Data/`, reference as `worlds/brokenworld/Data/maps/<file>`. Legacy `worlds/broken-world/` does NOT serve. Verify: `curl -sk --resolve fvtt.lwlt.me:443:192.168.0.189 https://fvtt.lwlt.me/<path>` → 200.
- **Everything Foundry-served lives under the nested `/srv/fvtt/data/Data/`** (not `/srv/fvtt/data/`): modules → `Data/modules/<id>/`, worlds → `Data/worlds/`, systems → `Data/systems/`. A 500 on a static file that should 404 = file exists but unreadable (ownership); a 404 = wrong path.
- MCP: `foundry` in pi runs the **lwoollett fork** (`bun ~/repos/foundryvtt-mcp/dist/index.js`): v14.369 Origin fix + actor/folder/scene CRUD (commits 953199d, 27da5a2, 81e4020). User `MCP` (Assistant role). `FOUNDRY_WRITE_ENABLED=true`.
- World must be ACTIVE (`/api/status`). After restarts may need manual UI launch.

## Bestiary art (DONE — supersedes the ComfyUI rig pipeline for current art)

- All 204 creatures have ink-style art in the vault (`Bestiary/images/<biome>/<slug>-{full,token}.png`, 408 files ~884MB), wired to actors: `img` = full art (sheet portrait), `prototypeToken.texture.src` = token art (canvas token), under `worlds/brokenworld/Data/bestiary/<biome>/`. Applier: `foundryvtt-mcp/scripts/apply-creature-images.ts` (idempotent).
- **Gotcha**: `updateActorAttribute` silently ACKs but writes top-level fields (`img`, `prototypeToken.*`) to the wrong `system.*` path — use raw `modifyDocument` Actor updates for top-level fields.
- Slug conventions in the vault tree are mixed (hyphens vs underscores per biome) — matching handles both.
- The ComfyUI rig pipeline (`~/Documents/lwlt/TTRPGs/BrokenWorld/Portraits/`) is retained only for future full-color portrait work. NO ComfyUI on the home network (standing rule) — rig only (4× RTX PRO 6000).

## v14 scene gotchas

- **Scenes REQUIRE ≥1 Level + `initialLevel` id** or client WebGL crashes in `_determineInitialLevel`. Fork's `create_scene` auto-includes (client-generated `_id`). Repair existing: two socket updates.
- **modifyDocument payload**: `{type, action, operation:{broadcast:true, pack:null, modifiedTime, updates|ids|data}}` — wrong shape = silent timeout.
- Raw-socket fixer pattern: GET /join cookie → POST /join (Origin header) → socket.io ws + cookie → `socket.timeout(20000).emit('modifyDocument', request, cb)`.
- Map backgrounds were still gray client-side after the img fix (2026-10-13) — asset serves 200, scenes updated; suspect browser cache. Next: hard refresh / Scene Config re-save; then vision-check a screenshot.

## Vision verification (session model can't see images)

- No `subagent` tool? Call GLM directly: z.ai coding endpoint, `image_url` data-URI + ≤6-point checklist, **max_tokens ≥ 2000** (reasoning burns small budgets → empty content looks like failure).
- Luke's Desktop screenshots: glob-copy (quoted literal paths with backslashes fail).

## World DB archaeology (LevelDB)

- Records: `!<collection>!<16-char id><ctrl bytes \x03>{json}` — keys sometimes plural (`!scenes!`, `!journal!`); allow `[\x00-\x1f]*` before `{`.
- Journal records: `{"name","pages":["<pageId>"],"folder","_id"}`; page records separate (`_id` at END).
- strings/python on `*.log`; tombstones overcount; `_id` often after the body — extract positionally.
- Foundry bundle is inside the container only (`docker exec fvtt sh -c "grep ..."`). HEXODDR=2 (pointy-top odd-r).

## SWADE actor data model (system 6.0.4)

- Bestiary art: all 204 actors wired — `img` = `bestiary/<biome>/<slug>-full.png`, prototypeToken = `<slug>-token.png`, under `worlds/brokenworld/Data/bestiary/`. Vault slug conventions are mixed (hyphens/underscores per biome) — matching handles both. Applier script: `scripts/apply-creature-images.ts` (idempotent, skips already-correct).
- **Statblock repair pipeline** (vault Bestiary docs = canonical): audit → diff → apply → enrich+fold. Scripts: `apply-statblock-fixes.ts` (dup removal, missing skills/abilities, stat sync from plan JSON), `enrich-abilities.ts` (stock abilities get templated rules-explainer HTML; unique keep vault prose; flavor dups fold into canonical AFTER enrichment). Pitfalls: md-bold regexes need EXACTLY two asterisks — a tripled `\*` silently matches nothing while the script 'succeeds'; `updateActorAttribute` takes flat dot-paths WITHOUT `system.` prefix; `createActorItem` needs `{type:'inline', item:{...}}`; fold flavor AFTER enrichment or the enrich pass erases folded text; **test-batch ~5 creatures + Luke sign-off BEFORE any full run**; plan JSONs are session-scoped — regenerate the diff before running.

- `system.attributes.{attr}.die.{sides,modifier}` (+ `smarts.animal:true`), `system.pace.default`, `system.stats.toughness.{value,armor}`, `system.stats.parry.{value,shield}`, `system.stats.size`, `system.wounds.{value,max}`, `system.wildcard`, `system.details.biography.value/notes`.
- Pin derived stats: `details.autoCalcParry:false` + `autoCalcToughness:false`.
- Embedded items: skill `{type:"skill",system:{attribute,die:{sides,modifier:0},"wild-die":{sides:6}}}`, ability `{type:"ability",system:{description}}`.
- Socket creates store `system` verbatim; defaults materialize on read — EXCEPT `wildcard`, `wounds.{value,max}`, `bennies.{value,max}`, which stay undefined and must be set explicitly on socket-created actors (Extra/Wild-Card status breaks otherwise).

## Bulk import playbook (fork scripts)

1. `scripts/mcp-call.ts` — single tool call over stdio (JSON-RPC init + ~6s auth wait).
2. `scripts/bulk-import.ts payload.json` — folders → journals → scenes → actors; `--only=`, `--dry`; ID regex `/IDs?:\*?\*?\s*([a-zA-Z0-9]{16})/g`; journal success needs journalId AND pageId; scene notes resolve by name or direct `journalId`+`pageId`.
3. Test-batch → inspect → delete → full run. No idempotency — re-runs duplicate.
4. Verify via fresh-connection search or LevelDB — `refresh_world_data` times out at scale.
5. **Patch discipline**: `python str.replace` silently no-ops on no-match — grep-verify; `bun run build` (strict tsc) must pass.

## Mapping pipeline (hexmaps)

- Hex ids are **CCRR** (col,row). Starting region = cols 01–03 × rows 05–08. 100 hex docs → 66 unique cells.
- **0306 = The Crash Site** (resolved 2026-10-13: Buried Spire moved into 0508 The Sporewood — spire buried beneath the fungi, Fungal Queen as gatekeeper; old Spire doc archived, Canopy Bridges connections fixed).
- **Pointy-top odd-r geometry (three stacked bugs before this was right — do not regress):**
  1. `grid.size` = hex WIDTH = column pitch (verified in HexagonalGrid.getCenterPoint: `x=(j+0.5)*size`, `y=1.1547·size·(0.75·i+0.5)`). Hex height H = 2/√3·size; row pitch = 0.75·H = 0.866·size. (Two wrong theories to avoid: 0.75·size as row pitch = flat-top formula; size = hex height — both produce progressive per-cell drift.)
  2. **Offset-row parity: Foundry HEXODDR offsets 0-based ODD rows = 1-based EVEN rows.** Offsetting 1-based odd rows yields a half-cell-flipped lattice (grid seams bisect drawn hexes).
  3. Origin: hex 0101 center must coincide with Foundry cell (1,0) center → margin_x = S, margin_y = 0; title/legend are overlay boxes, excluded from lattice math.
- Reference impl: `foundryvtt-mcp/scripts/regen-hexmaps.py` (renderer) + `apply-aligned-scenes.ts` (scene dims + note positions).
- **⚠️ FINAL RESOLUTION: Luke fixed grid alignment manually** (a grid size-scale factor ~0.91 in Scene Config — UI-only, invisible in the scene DB dump) after 5 agent attempts. Agent map re-uploads kept invalidating his calibration. **Rule: when a human is also adjusting the live system, stop editing shared state and coordinate first.** Live: world 1737×1273, region 2002×1396, grid.size 139/364 + Luke's scale. Renderer at margin_x=S + even-row offset reproduces the live PNGs pixel-for-pixel — never re-derive geometry or re-upload maps without re-measuring the live scene first.
- md→HTML converter pattern in `/tmp/hex-journals-payload.py`.

## Tactical battlemaps

- Battlemap hex rendering MUST match Foundry v14 odd-r pointy exactly (0-based), VERIFIED via `grid.getCenterPoint` probe: `center(c,r) = (c·S + (r%2==1)·S/2, H/2 + r·0.866·S)` — NO base offset, offset on 0-based ODD rows, cell(0,0) center at pixel (0, H/2). The world/region maps use margin_x=S + Luke's 0.91 grid scale (calibrated); tactical maps use scale 1.0 so use the pure formula. Grid size 64, scenes 1056×663 (15×10).
- Half-hex misalignment report = origin/margin mismatch, NOT parity (uniform shift vs alternating).
- NEVER guess the lattice: probe the live grid with `scene.grid.getCenterPoint({x,y})` FIRST — it returns the center of the cell containing that pixel, which pins the origin and row pitch empirically (0.866·S == 0.75·H, easy to confuse).
- After lattice-matching, the battlemap scenes still needed **shiftY = −18** (grid offset in scene config) to sit perfectly — the canvas origin vs image origin differs by ~H/4 on these small maps. If a freshly-lattice-matched map is off by a hair vertically, set shiftY −18 before re-rendering anything.
- **Battlemap scenes ALWAYS run shiftY = −18** (Luke's rule — do not bake offsets into renders or set 0) and **background scale 1 / fit fill**. shiftX = 32 (left pad).
- **SWADE advances**: `system.advances` = {mode:'expanded', value, rank, details, list}. The list is a Collection of entries `{type:0, notes, sort, planned, id, rank:0}` — **entries need UNIQUE non-empty `id`s**; empty/duplicate ids collapse and `value` is RECOMPUTED from surviving list entries (writing value:4 with bad entries lands as 1). Set list + value + rank together with generated 16-char ids.
- **Actor item updates**: description lives at `system.description` — `item.update({description})` top-level silently does nothing (ACK, no change). Always `item.update({system:{description}})`. Skill descriptions aren't in the swade.skills pack (empty there); test characters got hand-written one-liner descriptions for core skills.
- **Tokens created via `scene.createEmbeddedDocuments('Token', [{actorId}])` do NOT inherit prototypeToken art** in v14 — texture stays mystery-man.svg. After mass-creating tokens, re-set `texture.src` from `actor.prototypeToken.texture.src || actor.img`.
- **SWADE weapon items**: `system.damage` is a FormulaField — `'Str+d6'` FAILS validation silently (create ACKs, item vanishes; error only in UI notifications as "damage: is not a valid value"). Use plain dice `'1d6'` or `'@str+d6'`-style formulas. Gear type is `'gear'` (NOT `'equipment'`). Capture `ui.notifications.error` to see schema rejections — creates ACK even when validation fails.

- FINAL battlemap layout (2026-10-14, verified visually): render lattice at `x = 32 + c·S + (r%2==1)·S/2`, `y = 20 + H/2 + r·0.866·S` (20px top pad bakes the −18 shift; scenes run shiftX=32, shiftY=0), 996×663, border tight to hexes (+4px), tokens placed heroes (4,2) foes (8-10, 2-5).

## Scene backgrounds (v14)

- The fork's `create_scene` writes `img` (v12 field) — v14 uses `scene.background.src`, so created scenes show **no background** until fixed.
- **`Scene.update({background: {src}})` silently does NOT persist** (ACKs, stays null) — nor does server-side `modifyDocument` Scene-update, nor `update({img, 'background.src'})`. The ONLY reliable route: render `foundry.applications.sheets.SceneConfig`, set the file-picker's inner text input value + dispatch `change` (the picker's JS handler stores it), then dispatch `submit` on `sheet.form`. Verified persistent across sessions.
- Also: the sheet's `background.src` input has NO `name` attr (it's inside `<file-picker>`); query `sheet.element.querySelector('file-picker input')`.

## Item icons (compendium)

- Icons generated with the nvidia-image-gen skill (flux-klein, 512×512, ink-etching style prompts matching ImageGeneration.md) — stored at `worlds/brokenworld/Data/brokenworld-icons/<slug>.png`, bound to item `img`.
- **SWADE Item create gotcha**: `modifyDocument` Item-create with top-level `requirements`/`description` silently DROPS them (schema ignores unknown top-level keys, ACKs anyway). They must live under `system.requirements.value` / `system.description`. Verify imports by reading back from the pack, not by trusting ACKs.
- Browser automation vs v14 Foundry: sheet windows are `.application` (NOT `.window-app`); sidebar tabs are `button.ui-control[data-tab=...]`; use `evaluate()` DOM clicks — Playwright locator actionability checks time out on directory entries.

## SWADE ability items on NPC sheets

- Only abilities with `system.subtype = 'special'` render in the NPC sheet's Special Abilities list. Without it they don't render there (or post to chat) — **always set subtype='special'** on imported abilities.
- SWADE source: `showItem` → `document.show()` (chat dump); `openItem` → `sheet.render()` (opens sheet). Both exist as static actions on SwadeActorSheetV2.
- **Luke's preferred click behavior (left = sheet, right = chat)**: the system template does the opposite (`showItem` = chat on left-click). The tiny module `~/repos/fvtt-swade-ability-click/` (repo; deployed to rackpi2 `Data/modules/`) intercepts left-clicks capture-phase on `renderSwadeActorSheet` and opens the sheet; right-click keeps the chat dump. Deployed but not yet enabled via Manage Modules (GM action).
- Full schema for imported ability items (description, notes, subtype, grantsPowers, charges{...}, actions{count:0}) avoids blank chat cards.
- **Playwright automation**: v14 sheet windows are `.application` containers, not `.window-app`. Open sheets via `game.actors.getName(...).sheet.render(true)` inside `page.evaluate`; click via `element.click()` dispatched inside evaluate — Playwright locator clicks on directory entries hang on actionability checks. Drive the join screen via `#join-username`/`#join-password` + `form.requestSubmit()` (button click times out).

## Character & folder creation (v14)

- Character folder `type` must be `Actor` (capitalized) — lowercase fails Folder validation.
- Level-0 Branded Slave templates: `foundryvtt-mcp/scripts/make-branded-pcs.ts` (folder 'The Branded'; per Progression Mechanics (SWADE): all traits d4, no skills, wildcard:false, wounds.max 1, bennies 0/0, Pace 6, Branded Slave Major hindrance).

## Class Reworks → SWADE conversion (in progress)

- Source: `~/vaults/lwlt/TTRPGs/BrokenWorld/Class Reworks/` — 10 classes × 5 variants (~180-215 lines each, ~9k lines total). Every variant becomes an **edge chain**: signature edge requires its Path edge (already in world.broken-world), level gates map to Ranks (L1→Novice, L2-5→Seasoned, L6-9→Veteran, L10-13→Heroic, L14+→Legendary), level-gated upgrades become separate `Improved <Name>` edges at higher Ranks, no capstones.
- Conversion rules: THAC0/AC → Fighting/Toughness (never 2e math in descriptions); %/NWP skills → SWADE skills (Salvage/Jury-Rig exist as customs); condense liberally — balance register = official combat edges (Brawler/Frenzy tier); BrokenWorld ecological/AI/failure-mode flavor is preserved verbatim in descriptions.
- **Workflow**: conversion spec lives at `/tmp/conversion-spec.md` (session-scoped — recreate from this section); convert ONE exemplar variant → Luke reviews the register → then fan out remaining variants in parallel batches; outputs are JSON arrays `{name, type, requirements, description}` imported server-side into `world.broken-world` (see Compendium packs for the reliable route). Subagent delegation works well for the fan-out (one task per class).

## Compendium packs

- Create via browser console in-world: `CompendiumCollection.createCompendium({type:'Item', name:'<id>', label:'<Label>', system:'swade', package:'world'})` — no server socket event exists for pack creation.
- **`pack.createDocument()` in a browser session returns created docs but does NOT persist them** — they vanish with the session. The reliable import route is server-side `modifyDocument` with `operation.pack = 'world.<pack>'` via the MCP client (verified by LevelDB read-back). Delete the same way (`action:'delete', ids:[...]`).
- Verify imports in a FRESH browser session — the creating session shows in-memory docs that vanish.
- `world.broken-world` holds the session-1 set: Salvage/Jury-Rig skills; Branded Slave (canonical) / Scarred Brand / Salt-Sick / Cage-Blind hindrances; six Graduation path edges + salvager line (Scavenger's Eye → Salvage Network / Enchantment Salvage, Jury-Rigger) + Wreck-Diver + Brand-Scarred. Item JSON source is session-scoped (`/tmp/brokenworld-items.json`) — regenerate from the skill before re-importing.

## v14 Note schema (map pins)

- Fields are `entryId` (journal entry) + `pageId` (page) — **there is no `journalId` field on Notes**; updates setting it are silently dropped.
- `textAnchor` must be 0 (BOTTOM = Foundry default) or the label draws on top of the icon.
- Embedded-collection changes (Scene `levels`) cannot be done via Scene `update` — use `modifyDocument {type:'Level', action:'delete', operation:{parentUuid:'Scene.<sceneId>', ids:[...]}}`.
- Only 66 of the 100 drawn hexes have journals → 34 map hexes have no pins (expected until placeholder journals are made, if wanted).

## Content state

- ✅ 204 bestiary NPCs (10 biome folders); 120 journals (Hex Map Design deduped 2026-10-13, rebuilt as `tY5aayJn4lMW9Z3S`); 2 scenes with single Ground level each (dups removed), grid-EXACT aligned maps + all 75 pins positioned, linked to journals, textAnchor=BOTTOM.
- ⚠️ Cleanup remaining: 0305 naming (region doc "Rocky Outcrops" vs world "Skyfall Pass" — pre-existing); stale "0306 — The Buried Spire" journal in Foundry (KHmd9YbvailWZOIF, unlinked); fog unconfigured.
- ✅ 4 level-0 Branded Slave PCs in 'The Branded' folder (Branded 4471/58102/7713/60429 — all d4, no skills, Extra, 1 wound, Branded Slave hindrance); world.broken-world compendium (18 items); all 204 actors have creature art.
- ⏳ Queued: statblock repair for the other 199 actors (regenerate plan in-session); Silken Chain battle scene; nightly backups (one manual: rackpi2:/home/luke/brokenworld-backup-20261012.tar.gz); upstream PR; auto-launch test; Class Reworks conversion (design pass with Luke).
- 🚫 Exclude: LitRPG/, __pycache__/, Hexes/{brace-artifact}/, ._* AppleDouble files.
- ⏳ Class Reworks conversion in progress: Dreadnought (Warrior 04) exemplar conversion delegated to a subagent against the spec in this skill — Luke reviews the register before the remaining 47 variants fan out.

## 2e→SWADE mapping (bestiary)

THAC0 19+/–→Fighting d4 … ≤12→d12 (none if Attacks:None); HD→Str/Vig d6..d12; HP 40+/80+→+1/+2 Size; AC ≤0→armor +4 … ≥7→+0; Size T→-2 S→-1 M→0 L→+2 H→+3 G→+4; Move 6/9/12/15/18+→Pace 5/6/8/10/12 (`Fl`→Flight); Morale Fearless→Spirit d10+Fearless, ≤7→d4; Damage XdY→Str+dN ability text (raw dice preserved).
