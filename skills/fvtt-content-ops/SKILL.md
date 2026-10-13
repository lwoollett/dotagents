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

## Portraits pipeline (in progress)

- **NO ComfyUI on the home network** (standing rule) — generation happens on Luke's work rig (4× RTX PRO 6000).
- `~/Documents/lwlt/TTRPGs/BrokenWorld/Portraits/` holds: `portraits-pack.jsonl` (204 prompts: 2e-ink style bible from ImageGeneration.md + per-creature Visual Description + posture cue; slugged `file` names match actor names), `comfy-batch.py` (stdlib ComfyUI API driver, resumable, skips existing `out/` files), `README-portraits.md` (run sheet).
- When `Portraits/out/*.png` returns from the rig: set each actor `img` + `prototypeToken.texture.src` = `worlds/brokenworld/Data/portraits/<file>` (upload first), scripted via the MCP fork (update_actor_attributes patches system + prototypeToken dot-paths).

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
- **Statblock repair pipeline** (vault Bestiary docs = canonical): audit → diff → apply → enrich+fold. Scripts: `apply-statblock-fixes.ts` (dup removal, missing skills/abilities, stat sync from plan JSON), `enrich-abilities.ts` (stock abilities get templated rules-explainer HTML; unique keep vault prose; flavor dups fold into canonical AFTER enrichment). Pitfalls: md-bold regexes need EXACTLY two asterisks — a tripled `\*` silently matches nothing while the script 'succeeds'; `updateActorAttribute` takes flat dot-paths WITHOUT `system.` prefix; `createActorItem` needs `{type:'inline', item:{...}}`; **test-batch ~5 creatures + Luke sign-off BEFORE any full run**; plan JSONs are session-scoped — regenerate the diff before running.

- `system.attributes.{attr}.die.{sides,modifier}` (+ `smarts.animal:true`), `system.pace.default`, `system.stats.toughness.{value,armor}`, `system.stats.parry.{value,shield}`, `system.stats.size`, `system.wounds.{value,max}`, `system.wildcard`, `system.details.biography.value/notes`.
- Pin derived stats: `details.autoCalcParry:false` + `autoCalcToughness:false`.
- Embedded items: skill `{type:"skill",system:{attribute,die:{sides,modifier:0},"wild-die":{sides:6}}}`, ability `{type:"ability",system:{description}}`.
- Socket creates store `system` verbatim; defaults materialize on read.
- **Statblock repair pipeline** (vault Bestiary docs = canonical): audit → diff → apply → enrich+fold. Scripts in `foundryvtt-mcp/scripts/`: `apply-statblock-fixes.ts` (dup removal, missing skills/abilities, stat sync from plan JSON), `enrich-abilities.ts` (stock abilities get templated rules-explainer HTML; unique keep vault prose; flavor dups fold into canonical). Pitfalls: md-bold regexes need EXACTLY two asterisks — a tripled `\*` silently matches nothing while the script 'succeeds'; fold flavor AFTER enrichment or the enrich pass erases folded text; `updateActorAttribute` takes flat dot-paths WITHOUT `system.` prefix; `createActorItem` needs `{type:'inline', item:{...}}`; **test-batch (~5 creatures) + Luke sign-off BEFORE any full run**; plan JSONs are session-scoped — regenerate the diff before running.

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

## SWADE ability items on NPC sheets

- Only abilities with `system.subtype = 'special'` render in the NPC sheet's Special Abilities list. Without it they don't render there (or post to chat) — **always set subtype='special'** on imported abilities.
- SWADE binds ability clicks to `data-action='showItem'` → `document.show()` = chat dump. Luke wanted left-click = sheet open, right-click = chat. Solved with the tiny module `~/repos/fvtt-swade-ability-click/` (deployed to rackpi2 modules dir; enable via Manage Modules, GM only).
- SWADE source: `showItem` → `document.show()` (chat); `openItem` → `sheet.render()` (sheet). Both exist as static actions on SwadeActorSheetV2 (line ~18707 in swade.js).
- Full schema for imported ability items (description, notes, subtype, grantsPowers, charges{...}, actions{count:0}) avoids blank chat cards.
- **Click behavior**: `subtype:'special'` abilities bind to `data-action='showItem'` → left-click dumps to chat. Luke wants left-click = sheet open, right-click = chat. Module `~/repos/fvtt-swade-ability-click/` (deployed to rackpi2 `Data/modules/`) does capture-phase interception on `renderSwadeActorSheet`; deployed but needs GM to enable via Manage Modules. Playwright automation note: v14 client windows are `.application` containers, not `.window-app`; drive sheets via `game.actors.getName(...).sheet.render(true)` inside `page.evaluate` — DOM locator clicks on directory entries are unreliable.

## v14 Note schema (map pins)

- Fields are `entryId` (journal entry) + `pageId` (page) — **there is no `journalId` field on Notes**; updates setting it are silently dropped.
- `textAnchor` must be 0 (BOTTOM = Foundry default) or the label draws on top of the icon.
- Embedded-collection changes (Scene `levels`) cannot be done via Scene `update` — use `modifyDocument {type:'Level', action:'delete', operation:{parentUuid:'Scene.<sceneId>', ids:[...]}}`.
- Only 66 of the 100 drawn hexes have journals → 34 map hexes have no pins (expected until placeholder journals are made, if wanted).

## Content state

- ✅ 204 bestiary NPCs (10 biome folders); 120 journals (Hex Map Design deduped 2026-10-13, rebuilt as `tY5aayJn4lMW9Z3S`); 2 scenes with single Ground level each (dups removed), grid-EXACT aligned maps + all 75 pins positioned, linked to journals, textAnchor=BOTTOM.
- ⚠️ Cleanup remaining: 0305 naming (region doc "Rocky Outcrops" vs world "Skyfall Pass" — pre-existing); stale "0306 — The Buried Spire" journal in Foundry (KHmd9YbvailWZOIF, unlinked); fog unconfigured.
- ⏳ Queued: portraits set-on-actors (awaiting rig output); Silken Chain battle scene; 4 level-0 PC actors; Starting Area Bestiary actors; nightly backups (one manual: rackpi2:/home/luke/brokenworld-backup-20261012.tar.gz); upstream PR; auto-launch test.
- 🚫 Exclude: LitRPG/, __pycache__/, Hexes/{brace-artifact}/, ._* AppleDouble files.

## 2e→SWADE mapping (bestiary)

THAC0 19+/–→Fighting d4 … ≤12→d12 (none if Attacks:None); HD→Str/Vig d6..d12; HP 40+/80+→+1/+2 Size; AC ≤0→armor +4 … ≥7→+0; Size T→-2 S→-1 M→0 L→+2 H→+3 G→+4; Move 6/9/12/15/18+→Pace 5/6/8/10/12 (`Fl`→Flight); Morale Fearless→Spirit d10+Fearless, ≤7→d4; Damage XdY→Str+dN ability text (raw dice preserved).
