---
name: "jade-to-zom"
description: "Port or RUN a JADE/Orb app on zom at ~/repos/zom — two paths: codegen (zom-convert/hand port: schema mapping table, Orb route/template/session/SSE conversion, JADE quirk checklist) or the JIZZ runtime facsimile (serve the .scm directly, zero codegen, journey gate); verification bar"
---

# Converting a JADE/Orb example app to zom

## Two paths — pick first

1. **Codegen (this skill's main procedure)**: convert the `.scm` to a
   typed Zig app (`zom-convert` / hand port). Best when you want a
   maintainable Zig codebase, hand-tuned fixes, or the app diverges
   from its schema.
2. **Runtime facsimile — JIZZ (zero codegen)**: serve the `.scm`
   DIRECTLY: `zig build jizz && ./zig-out/bin/zom-jizz <a.scm>
   [b.scm ...] --db app.db --serve <appdir> [--port N]`. The scm
   loads as dynamic zom classes (`zom.scm.load`), the method bodies
   execute through the tree-walking interpreter (`src/scm/interp.zig`),
   and the Orb host serves routes/templates/SSE from the app dir.
   Multiple `.scm` positionals merge (richer definition wins on
   stub collisions). Seeding scripts run headless:
   `--exec 'call JadeScript.populateData; commit'` (JVSummit's loads
   its XML data files via parseFile). **The run gate**:
   `tools/jizz/journey.sh` drives real user journeys on all four
   corpus apps (register/login, two-seat poker with blinds, XML seed
   + login + chat, login + album create) incl. durable-session
   restart proofs — keep it 4/4 green.
   JIZZ semantics worth knowing (each bit a corpus app):
   - IOrbRoute phase semantics: `execute()` runs on EVERY verb and
     the request COMMITS unless it returns Failure(0) (JADE updating
     methods commit at exit); render is read-only. GET-mutates is
     normal (Dealer seats players on GET /).
   - Templates: `<@@ @@>` escapes STRING exprs but Binary-typed attrs
     render RAW (pre-rendered fragments); `<%% %%>` always raw;
     `<$$ name [expr] $$>` includes — the `addHtmlTemplate` table is
     authoritative for names (backslash paths, subdirs);
     `addDynamicTemplate(name, Class)` dispatches the class's
     `render(object)` (state/session-dependent fragments).
   - Dict refs with a peerOf/parentOf inverse resolve through the
     BACK-REF (membership from the inverse), owned-seq storage only
     for refs without a pairing. Multi-dict elems (ById+ByName): ONE
     root rel keyed by the LAST-declared dict's field — siblings scan
     with their own key field.
   - `persistEntity` facsimile: TA class → persistent class by name
     (AlbumTA→Album), same-named field copy + type-matched IR ref
     copy (albumTA.user → Album.myUser).
   - Durable sessions: a host-injected JizzSession class persists
     cookie tokens in the db — restarts keep cookies valid.
   - Character attrs are TEXT (1-char strings), collections are
     1-based, `s[a:b]`/`s[i]` slice/index, `#[hex]` binary literals.

## Procedure (codegen path)

1. **Read the source fully before writing anything.**
	`<App>/<App>Schema.scm`: `typeHeaders` (class list),
	`membershipDefinitions`, `memberKeyDefinitions`,
	`inverseDefinitions`, `databaseDefinitions` (ignore),
	`typeSources` (method bodies — the actual behavior spec, incl.
	`OLD`/`OLD1` dead variants you can drop). Plus the app README and
	the template directory (`new/*.html`, `style.css`, any
	`assets/js/orb-script.js` for Orb's client contract).
2. **Scaffold the consumer app** (`~/repos/<repo>/<app>/`):
	`build.zig.zon` with `.name` in underscores and path deps
	(`.zom`, `.orbkit` — verify relative depth; a wrong depth surfaces
	as FileNotFound); fabricate a fingerprint, then paste the value
	zig's error suggests (suggestions ROTATE per run — rerun and the
	suggested value changes; just take one); `build.zig` wiring the
	dependency modules into app + test roots; run steps with
	`addPassthruArgs()`.
3. **Map the schema** to `src/models/models.zig` with `auto_ids =
	true` structs (table below). Preserve the source's constants
	(state numbers, blinds, category values) so the port is diffable
	against the original. NOTE: `mkIter` over a relationship REQUIRES
	that relationship to declare `member_key` — give singletons a
	unique key on a stable field (id/email/code) to make "all
	instances" iteration possible.
4. **Port method sources** into an engine module: all functions take
	`tx: *zom.Transaction` (+ arena + ONE threaded `now_ms` for
	timers) and NEVER commit — the caller owns the transaction. Pure
	logic (evaluators, scoring) goes in its own module with unit tests.
5. **Web layer**: templates as real files under `src/web/`, a small
	binder, routes + cookie sessions in `src/main.zig`. Handlers return
	`void` — use `catch` (not `try`) inside them; render pages BEFORE
	`tx.commit()` and never touch a committed tx again.
6. **Live updates: real SSE** (see the SSE section below).
7. **Tests per module** + one engine-level suite against a real zom db
	(`std.testing.tmpDir(.{})`, path `".zig-cache/tmp/{s}/t.db"` with
	`tmp.sub_path` via `std.fmt.allocPrintSentinel`, typed `[:0]const u8`
	so free() matches the sentinel allocation, `registerClass` every
	class, `.event_log = .off`). CAUTION: objects created AND deleted
	in one tx bypass cascade entirely — commit setup data, then test
	cascade deletes in a fresh tx.
8. **curl smoke test** driving the full user flow with cookie jars —
	fresh jars per db wipe; keep each curl batch inside turn-timer
	windows; verify SSE with `curl -N --max-time 5 -H "Accept:
	text/event-stream"` in the background, then mutate and grep for
	`event: add/update`. Kill ALL leftover server processes and check
	the port is free (`lsof -ti :PORT`) before re-launching — a stale
	old binary silently serving the port causes phantom 401s.
9. **README**: mapping table + deliberate divergences (below).

## Schema → zom mapping

| JADE | zom |
|---|---|
| class in `typeHeaders` | struct with `pub const zom = .{ .auto_ids = true, .layout_version = 1, .relationships = ... }` |
| `constantDefinitions` | `pub const` on the struct (same values) |
| attribute fields | plain fields (ints/floats/bool/`[]const u8`/optionals; `u8` rejected pre-0.4 — use i32; 0.4 allows u8..u64) |
| `referenceDefinitions` + `inverseDefinitions` | `?Ref(T)` field + `.relationships` entry (`.cardinality`, `.on_delete`) |
| `id = lastInstance.id + 1` counters | `.auto_increment = .{ .id = .{} }` (GLOBAL per class, monotone — per-room restarts don't happen) |
| Array subclasses (`implicitMemberInverse`, e.g. `CardArray`) | `tx.createSeq(T)`, serial stored as an i64 property, rebuilt via `tx.collectionFromSerial(zom.SeqRef(T), @intCast(stored))`; `tx.seqAppend` returns void |
| M2M collections (speaker arrays, upvote sets) | Seq of refs on one side (serial property); membership via seq scan |
| `MemberKeyDictionary` subclasses | `.member_key = .{ .field = ..., .unique = ... }` on the child's relationship; `tx.mkGet`/`tx.mkIter` (entries are `.key`/`.member`) |
| compound member keys (user+content) | enforce in engine code (scan `inverseOf` and filter) |
| `Felt.firstInstance` / per-app singletons | named root: `tx.getRoot(T, "name")` / `tx.setRoot` |
| DynaDictionaries rebuilt per request | request-arena sorts |
| transient objects (`create X transient`) | plain stack values / arena slices — nothing persisted |
| `beginTimer(n, Timer_OneShot, tag)` + `timerEvent` | **orbkit.timers** (v0.7.0): `timers.default.begin/end(serial, ms, repeating, tag)` from engine code; the app main pumps `fireDue(now, &fired)` under the db lock and dispatches — or keep the hand pattern (`deadline_ms` field + ticker calling `engine.tick`) when the deadline wants to persist |
| `app.generateUuid` | `orbkit.shortId` (16 hex) or `orbkit.uuidV4` (36-char); the converter emits `xlateUuid` (uuidV4) |
| `GameUtils@uniformRandom` | `extern fn arc4random_uniform(upper: u32) u32` |
| `sendMsg` cross-thread poke | direct function call (single-threaded engine under a mutex) |
| `app.doWindowEvents(ms)` pacing | delete |
| `protected`/`readonly` modifiers | enforce in engine code, not the model |
| `instances.purge` cleanup scripts | cascade delete from the root, or document a db wipe |
| TAF framework (transaction agents, soft locks, notifications) | zom transactions wholesale — drop ~2000 lines, keep the 4 domain classes |

## Orb web layer → orbkit (zom-orb-conversion/orbkit)

- **Binder**: `<@@ k @@>` escaped property text (register `ctx.text`;
	`ctx.raw` for pre-rendered HTML like `view`); `<%% expr %%>` RAW
	method output (entity strings like `&clubs;` must pass through —
	`ctx.method`); `<$$ inner $$>` pre-rendered includes keyed by the
	full trimmed inner text (`ctx.inc`, e.g. `"card_visible hand"`).
	Substitution order @@ → %% → $$; the @@ pass resolving INSIDE %%
	inners is how nested `<%% trim <@@ time_start @@> %%>` works (the
	app registers the post-substitution key, e.g. `"trim 9:00:00"`).
	Unbound directives render empty + log.
- **Routes**: `orbkit.Server(App).open(port, .{}, App.handle)`;
	router patterns use `:param`; query params via the STATIC
	`orbkit.Req.queryValue(req.query, "k")` (it is not a method).
- **Sessions**: `orbkit.Sessions` (in-memory token map; value is
	app-defined — dealer binds `<gameid>.<serial>` so wiped dbs never
	alias players). `start/end/get` per request.
- **Assets**: embedded table `{path, mime, body, cache}` served by
	`serveAsset`; the Ouroboros client at `/orb-script.js`
	(`orbkit.client_asset`).
- **Templates**: keep as real files in `src/web/` with Orb's
	directive syntax intact, embedded via `@embedFile` — never build
	markup from Zig multiline string literals.

## Live updates: full SSE (the Ouroboros contract)

- Client (`orb-script.js`) is Orb's, verbatim: EventSource per
	`data-orb-live`; `add` appends parsed nodes (DOMParser — innerHTML
	trips XSS lints and is identical here), `update` replaces by
	`data-orb-id`, `remove` deletes by id, `beat` noop; submit/trigger
	POSTs return fragments whose id'd elements replace in-document
	elements; `data-orb-navigate` pushes history; 204+
	X-Ouroboros-Move navigates; decache resyncs by refetching the URL.
- Server (`orbkit.sse.LiveHub`): each SSE connection registers a Sub
	with a heap ctx (dupe of the session value + `ctx_deinit`) that the
	render fn RE-RESOLVES per render. After every commit the app calls
	`hub.bump()`; each sub re-renders the channel's element list and
	diffs vs last-pushed state: adds in order, updates on changed html,
	removes last with id-only payload. Initial sync is SILENT (the page
	render already has state; emitting would restart CSS animations).
	A per-sub tick fn (passed at subscribe) covers JADE
	beginTimer/updateObjectEdition: push update events when computed
	state (agenda expiry, turn timers) flips.
- Channel key = the full `data-orb-live` URL incl. query (chat rooms,
	projector variants). GET without `Accept: text/event-stream`
	returns the full fragment — the decache path, and it must be
	VIEWER-specific too (cookies ride the fetch).
- Zig 0.17 has no `std.Thread.Sleep`: the sub loop sleeps via a libc
	`usleep` extern (orbkit.sleepMs).

## .ddx forms → HTML web pages

The `.ddx` beside each `.scm` is the XML form export. Convert with
either path:

- `zig build convert && zom-convert forms <schemas.scm> --out <dir>`
  (codegen) or `zom-jizz --emit-forms <dir>` — one self-contained
  absolute-positioned HTML page per form + index.html.
- `zom-jizz --serve` serves them live at `/forms` + `/forms/<Name>`
  (discovery: same-basename `.ddx` + every `.ddx` in each schema dir).

Structure gotchas (all bit):
- `<Form locale name>` → caption/clientWidth/clientHeight +
  `<controlList>` of typed controls; coordinates are PARENT-relative
  — children nest inside parent elements in the HTML.
- Same-name forms appear per-locale: dedupe to the richest control
  list (appendForm). Empty subclass forms ADOPT the parent form's
  controls via the `.scm` subclassOf chain (EditAgentForm renders
  EditAddressableEntityForm's layout under its own caption).
- Erewhon's forms all live in ErewhonViewSchema.ddx — do NOT add the
  View schema to a REST-serving chain just to get them (its GUI-era
  ErewhonRestService wins the merge and shadows the DTO one).

## JADE quirks to check for in every port

Found in these apps — fix rather than port faithfully, and document:
1. DealerApp: blinds seeded the acted set (SB lost its pre-flop
	option); showdown filtered `stack > 0` (excluded all-ins);
	bestCandidate picked one winner on exact ties (slot-based scoring);
	FoldRoute let ANY session fold the current player.
2. AnyList: passwords plain text (hash: sha256(salt‖pw),
	timing-safe eql); the edit-content route rendered nothing and its
	submit was never registered (port completes it); activity feed
	appends live but renders newest-first on load (original quirk kept).
3. Upstream typos (`StartDyanamicTemplate`) — quote verbatim only,
	never propagate into new names.

## Zig 0.17 + zom 0.4 traps (symptom → fix)

1. `std.Thread.sleep`/`std.Thread.Mutex` gone → usleep extern /
	`zom.Mutex`.
2. `ArrayListUnmanaged.writer(alloc)` gone → `.print(alloc, fmt,
	args)` / appendSlice.
3. `std.testing.allocator()` → field, no parens.
4. `{d:0>2}` on SIGNED ints zero-pads the sign ("+0") → cast to
	unsigned (clock digits!).
5. `std.fs.cwd()` gone → `std.Io.Dir.cwd().createDirPath(io, "data")`
	with `io` from `std.process.Init`.
6. zom 0.5: every iterator yields an entry with `.member` (`seqIter`
	adds `.position`, dict/mkIter add `.key`); on 0.4 `inverseOf().next()`
	yielded the ref DIRECTLY (migration: `|e| ... e.member`).
7. `tx.commit()` returns an error union — `catch` before switching on
	`CommitResult`.
8. `@intCast` inside `tx.set/create` (anytype) needs `@as(i64,
	@intCast(x))`.
9. Same-tx create+delete: zom 0.5 routes it through the commit-time
	planner (cascade applies at commit — assert POST-commit); zom 0.4
	left created children orphaned (commit setup first).
10. Render inside the tx, BEFORE commit; a committed tx is closed.
11. Void HTTP handlers cannot `try` — `catch {}` or return early.

## Verification bar

- `zig build test` green per package (orbkit + each app).
- `zig build` clean; binaries produced.
- Live curl smoke test of the full user flow (setup → core loop →
	completion), SSE add/update events observed on a streaming
	connection, restart persistence proof.
- Engine invariants asserted (chip/card conservation, cascade
	coverage, per-user uniqueness).
