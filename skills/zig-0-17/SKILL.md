---
name: "zig-0-17"
description: "Write and debug Zig 0.17 code — stdlib removals/renames (Mutex, clocks, crypto random, dupeZ, intToEnum, b.args, find* family, trimEnd), typeInfo parallel arrays, comptime discipline (eval-branch quota, comptime-var escapes, @Vector comptime indices), build-system traps that silently skip tests (addTest without addRunArtifact, missing .optimize, cache false hits), error-union/anytype idioms, ArrayList unmanaged, Io.Dir/process.Init/file shapes, std.http.Client + SSE streaming call chain, Io.Reader delimiter trap, raw-mode TUI primitives (termios/fcntl, key decoder) and how to pty-test it, test-runner stderr capture and build-cache gotchas. Use when writing/building/testing any Zig code, porting older Zig snippets, or when a compile error names an API that no longer exists."
---

# Zig 0.17 usage — removals, traps, idioms

Every trap below is symptom → cause → fix, from real hits (zom, zmk, zigharness, AoC, consumer apps). Zig 0.17.0/0.17.1; pin the version per project.

## Standard-library removals and renames (symptom: "not found" / no such field)

1. **`std.Thread.Mutex` / `std.Thread.Futex` gone** → mutexes are `std.Io.Mutex` and take an `Io` parameter. In libraries that don't want an Io in the public API, roll a tiny pthread/OS mutex (zom's `src/runtime/mutex.zig` pattern) or take an `Io` param explicitly.
2. **No clock in `std.time`, no `std.Thread.sleep`, no `std.crypto.random` without an `Io`** → libc directly: `extern fn clock_gettime(clock_id: c_int, tp: *timespec) c_int;` (with per-OS `CLOCK_MONOTONIC`), `usleep(useconds_t)`, `arc4random_buf(buf, n)` (macOS/BSD) / `getrandom(buf, n, 0)` (Linux). For unbiased bounded draws: `arc4random_uniform(upper)`. If a dependency already exports it (zom: `zom.fillRandomBytes`), use that instead of re-declaring externs. Std-path shapes: `Io.Timestamp.now(io, .real).toMilliseconds()`; sleep `std.Io.sleep(io, std.Io.Duration.fromMilliseconds(ms), .awake)` — the monotonic clock is named `.awake`, NOT `.monotonic` (Clock enum: real/awake/boot/cpu_process/cpu_thread).
3. **`Allocator.dupeZ` and `fmt.allocPrintZ` gone** → `alloc.dupe(u8, x)` stays; for NUL-terminated use `std.fmt.allocPrintSentinel(alloc, fmt, args, 0)`.
4. **`std.meta.intToEnum` gone** → range-check then cast: check the int against the enum's `@intFromEnum` bounds (or `@typeInfo(E).@"enum".field_values`), then `@enumFromInt(int)`.
5. **`std.builtin.mode` gone** → `@import("builtin").mode`.
6. **`b.args` and `b.build_root` gone from Build** → `run_cmd.addPassthruArgs()`; read build files via `b.root.root_dir.handle.readFileAlloc(b.graph.io, sub, b.allocator, .limited(n))` with `b.root.joinString(b.allocator, rel)`.
7. **`std.testing.*` is compile-gated to test builds** — non-test executables need their own expect/fail helpers; don't import std.testing outside `test` blocks.
8. **Array repetition `[_]u8{0} ** 15` removed** → `var a: [15]u8 = @splat(0);` (nested grids: `@splat(@splat(false))` per dimension; the error message misleadingly complains about whitespace around `*`).
9. **`std.Io.Dir` has no `realpathAlloc`/`realpath`** — tmp-dir test paths: `std.fmt.allocPrintSentinel(alloc, ".zig-cache/tmp/{s}/t.db", .{tmp.sub_path}, 0)` from `std.testing.tmpDir(.{})`; read files with `std.Io.Dir.cwd().readFile(std.testing.io, path, &buf)`.
10. **`std.mem.trimRight` gone** → `std.mem.trimEnd` (same signature). Freeing a `trimEnd`/trim SUBSLICE of a `readFileAlloc` allocation panics ("free of invalid memory") — return `alloc.dupe` of the trimmed slice or always hand callers owned allocations.
11. **`std.mem` search — both families compile in 0.17.1**: classic `indexOf*` (`indexOf`, `indexOfPos`, `indexOfPosLinear`, `indexOfScalar`, `indexOfAny`, `lastIndexOf*`) and the newer `find*` (`find`, `findPos`, `findPosLinear`, `findScalar`, `findScalarLast`, `findAny`, `findLastAny`, `findLastLinear`; explicit-position form `findPos(T, haystack, start_index, needle)`). If one spelling errors "no field or member function named … in mem.zig", the other family is the fix.

## Language traps

1. **`@typeInfo(T).@"struct"` uses parallel arrays**: `field_names`, `field_types`, `field_attrs` — defaults come from `field_attrs[i].defaultValue(FT)` (a function call), NOT a `default_value` field. Enums: `field_names`/`field_values`; unions: `field_names`/`field_types`; `@typeInfo(T).@"enum".fields` is GONE. Iterate `inline for (info.field_names, 0..) |name, i| ... @enumFromInt(i)` — but `for (EnumType, 0..)` no longer compiles ("type is not indexable and not a range"); iterate an explicit `const values = [_]T{...}` array.
2. **`try x catch …` double-handling is a compile error** — one or the other.
3. **`var arr: [N]SomeStruct = undefined` skips field default initializers** — use `@splat(SomeStruct{})` or fill explicitly.
4. **Declarations between struct fields are a compile error** ("declarations are not allowed between container fields") — keep fields contiguous.
5. **Renaming an `extern fn` to dodge a name shadow BREAKS symbol binding** — use the `@extern` namespace pattern (see zom `transport/net.zig`).
6. **Extern-struct u32 fields store native endianness** — network-order fields need `std.mem.nativeToBig` (the `sockaddr_in.addr` trap).
7. **`switch (expr catch {})` fails** when the success type is non-void ("operand is void"): bind first, then switch. Same class: field access on an error union — parenthesize `(try f()).field`, never `try f().field`.
8. **`@intCast` needs a known result type** — through `anytype` parameters the inference is lost: write `@as(i64, @intCast(x))`.
9. **A struct's `pub const zom`-style decl shadows a module import of the same name inside that struct** — alias at file scope (`const Ref = zom.Ref;`) and never reference the import by name inside the declaring struct.
10. **`slice.* = …` assignment on runtime-length slices doesn't compile** — use `@memcpy(dst_slice, src_slice)`.
11. **`-%` is WRAPPING sub** (wraps around 0 — almost never what you want for damage/length math); `-|` is saturating sub.
12. **Syntax (0.17.1)**: `for (xs) |*c| if (c.* == '\n') c.* = ' ';` → "invalid left-hand side to assignment" — brace the body. `\\` multiline literals run to the end of the line, so a `pub const x =` line followed by `\\…` has no terminating `;` — put `;` on its own line or end with `++ ""`; `zig fmt` DELETES blank continuation lines inside `\\` strings (never store served bytes — embedded HTML! — in them; use `@embedFile`); they also PRESERVE the line breaks between source lines, so single-line wire formats (JSON-RPC over stdio) must use ordinary `""` literals (escape `\"`), concatenated with `++`. Switch range prongs must exclude bytes earlier prongs already handle (0x08 backspace vs `0x01...0x1a`). `resume` is a keyword: not usable as a field or local name.
13. **Hash-map KEYS are stored as slices, not copied** — never free/overwrite a buffer used as a key before rehashing (panics deep in `grow`/`putAssumeCapacityNoClobberContext`); dupe keys the map owns, free via keyIterator. Managed maps still work: `std.AutoHashMap(K,V).init(alloc)` + `.put/.get/.contains/.count/.keyIterator`.

## Comptime discipline

1. **A function whose body is `comptime { ... return ...; }` is comptime-call-only.** Symptom: "function called at runtime cannot return value at comptime". Fix call sites with `const def = comptime f(T);`.
2. **Comptime-local storage cannot cross into runtime.** Symptom: "runtime value contains reference to comptime var". Anything built into a comptime-local array and returned by slice must stay in comptime contexts (`comptime { ... @compileError/assert ... }`); for runtime use, re-materialize the values (scalars are fine).
3. **Heavy comptime loops blow the default 1000 eval-branch quota.** Symptom: "evaluation exceeded 1000 backwards branches". Fix: `@setEvalBranchQuota(1_000_000);` at the top of EACH heavy fn — nested comptime calls do NOT inherit the caller's quota.
4. `comptime` blocks can `break :label` values; `inline for` over comptime slices keeps per-iteration comptime facts (`if (comptime std.mem.eql(...))` prunes branches).
5. **`@Vector` element access needs comptime-known indices** — for lane extraction build transposed scalar arrays and `inline for` (AoC SIMD MD5: reading a `@Vector` lane with a runtime index fails; transpose to `[4]u32` scalar arrays first).

## Build system — traps that LIE GREEN

1. **`test_step.dependOn(&the_test_compile.step)` without `b.addRunArtifact(the_test)` makes the step a COMPILE CHECK ONLY** (`-fno-emit-bin` appears in `--verbose`): zero tests execute, the build reports success. Every `addTest` needs its own `addRunArtifact` dependency. Recipe when a suite is suspiciously green: append `try std.testing.expect(false)` — if the build still passes, tests aren't running.
2. **`b.createModule` without `.optimize = optimize` silently compiles that module's test step in Debug under `-Doptimize=ReleaseSafe`** — set `.optimize` on test root modules explicitly.
3. **A crashed test binary hangs `zig build test`'s listen-mode runner forever.** Bisect with `zig build test -Dtest-filter=<substring>`, or run the cached binary directly: `.zig-cache/o/*/test`.
4. **Same-length single-token edits (4→99) can falsely hit the compile cache** when sabotaging a test to verify it runs — change content length or clear `.zig-cache/h`.
5. **`zig build -Doptimize=ReleaseSafe`** (NOT `--release-safe`).
6. **`@import` requires a string LITERAL** — `@import(std.fmt.comptimePrint(...))` inside `inline for` is a compile error. To aggregate many generated imports, generate a .zig file with one literal import line per target.
7. **C sources on a module are compiled and linked into EVERY exe that imports the module** — C is never lazily analyzed. For a heavy optional dep, scan consumer sources at configure time and add the module import only when the file contains an uncommented `@import("name")`.
8. **A file cannot `@import("../x.zig")` above its module root** ("import of file outside module path") — register shared code as a named module. A file also cannot be reachable both as a file-import and as a named module's root ("file exists in modules 'root' and 'x'") — import it by module name only.

## Process entry, files, and IO shapes (0.17.1, compiled + run)

- `pub fn main(init: std.process.Init) !void`: `init.io`, `init.arena.allocator()`, `init.gpa`, `init.environ_map.get("X")`. Args: `try init.minimal.args.toSlice(arena)` (argv[0] included) or `std.process.Args.Iterator.initAllocator(init.minimal.args, init.gpa)` — `next()` returns a plain optional (`?[:0]const u8`), no error union; `std.process.Args` is a struct with an `Iterator`, not sliceable.
- Every Dir/File method takes `io: Io`: `std.Io.Dir.cwd().openDir(io, path, .{})` / `dir.close(io)` / `dir.iterate()` then `it.next(io)` (iterator next also takes io); `dir.access(io, path, .{})` returns an error union (`if (access(...)) |_| ok else |_| missing`); `readFileAlloc(io, path, alloc, .limited(n) | .unlimited)`; `writeFile(io, .{ .sub_path, .data })` (creates + truncates); `createDirPath(io, path)`; `std.Io.File.isTty(file, io)`. **`Io.Limit` is an enum, not a struct**: `Io.Limit.limited(64 << 20)`, never `.{ .max = ... }` — and the limit is INCLUSIVE (a file of exactly n bytes returns `error.StreamTooLong`; use n+1 and length-check). `std.fs.path.dirname` still exists for parent-dir logic.
- stdout: `std.Io.File.Writer = .init(.stdout(), io, &buffer)` then `&fw.interface` (call `.flush()` to emit). **`std.Io.File.writer()` is POSITIONAL (`pos = 0`)**: every fresh writer starts at offset 0, so with stdout redirected to a file each writer OVERWRITES prior output (invisible under a pipe). Use `File.stdout().writerStreaming(io, &buf)` (what `std.Build` itself does) with ONE process-wide writer; `&fw.interface` is the `*Io.Writer`.
- Timeouts/Duration: `Io.Clock.Duration` is a struct `{ raw: Io.Duration, clock }`, NOT a factory — `{ .duration = .{ .raw = .fromMilliseconds(ms), .clock = .boot } }`; sleep with `(std.Io.Timeout{...}).sleep(io)`.
- `std.process.run(gpa, io, .{ .argv, .cwd = .{ .path = dir }, .stdout_limit = .limited(n), .timeout })` → `RunResult{ .term, .stdout, .stderr }` (caller frees). `{t}` on `Child.Term` printed only the tag name; call `term.format(w)` for "exited with code N".
- `std.ArrayList(T)` is UNMANAGED by default: `var list: std.ArrayList(T) = .empty;`, every method takes the allocator (`list.append(alloc, x)`, `toOwnedSlice(alloc)`, `deinit(alloc)`); `pop()` takes none. `std.Io.Writer.Allocating.toOwnedSlice()` takes none. Hash maps: `std.AutoHashMapUnmanaged(K,V) = .empty` (managed `init(alloc)` also works — see language trap 13).

## HTTP and SSE (std.http.Client, verified against NVIDIA NIM)

- Client: `var client: std.http.Client = .{ .allocator = alloc, .io = io };` `defer client.deinit();` — TLS with the system CA bundle works out of the box.
- Simple request: `client.fetch(.{ .location = .{ .url = ... }, .method, .payload = ?[]const u8, .response_writer = &allocating.writer, .headers = .{ .user_agent = .{ .override = ... }, .content_type = .{ .override = ... } }, .extra_headers = &.{ .{ .name = "Cookie", .value = ... } } })` → `FetchResult{ .status }` (`@intFromEnum(status)` for the code). Capture bodies with `std.Io.Writer.Allocating = .init(alloc)` then `.written()`/`.toOwnedSlice()`.
- Streaming/SSE call chain:

```zig
var req = try std.http.Client.request(&client, .POST, uri, .{
    .redirect_behavior = .unhandled,
    .extra_headers = &.{ .{ .name = "authorization", .value = auth }, .{ .name = "accept", .value = "text/event-stream" } },
    .keep_alive = false,
});                                                                    // error set: Client.RequestError
defer req.deinit();
try req.sendBodyComplete(body);                                        // body is []u8 (scratch); sets content-length; flushes
var response = try req.receiveHead(&.{});                              // Client.Request.ReceiveHeadError
// non-200: response.reader(&tb) + appendRemainingUnlimited to get the body
const reader = response.readerDecompressing(transfer_buffer, &decompress, decompress_buffer); // buffer ≥ longest line (256 KB)
while (true) {
    const line = reader.takeDelimiter('\n') catch |e| switch (e) { ... } orelse break;  // null = EOF
}
```

- **`Io.Reader.takeDelimiterExclusive` NEVER consumes the delimiter**: it tosses only the line, so the next call finds a zero-length line at the seek position and spins forever returning empty slices (no error, 400 "lines" in 2 ms). Use `takeDelimiter` (optional; consumes; `null` at EOF; `StreamTooLong` if a line exceeds the buffer — add it to the error set) — or `takeDelimiterInclusive('\n')` + `trimEnd(line, "\n\r")`, salvaging a final unterminated line from `stdin.buffer[stdin.seek..stdin.end]` on `error.EndOfStream`. `ReadFailed` → `response.bodyErr()` for the cause.
- No read timeout exists in the request path (only `connectTcpOptions.timeout`); a stalled read can only be cut at a higher level.
- OpenAI SSE shapes (NIM): `reasoning_content` deltas first, then `content`, then ONE `tool_calls` delta carrying `index`/`id`/`function.name`/`arguments` with `finish_reason: "tool_calls"` on the same chunk, then a `choices: []` usage trailer, then `data: [DONE]`. Assemble tool calls by `index`, concatenating name/argument fragments. 200 headers: `text/event-stream`, chunked, identity. 503 (`Overloaded`, queue max_wait_ms ~15 s) arrives with a chunked JSON body.
- NIM free tier is a usable OpenAI-compatible tool-calling backend (`NVIDIA_API_KEY`, `integrate.api.nvidia.com/v1`) but 503s in bursts — retry 429/503 with exponential backoff (2 s → 30 s cap, 8 attempts), only ever before the first chunk.

## JSON, strings, dates

- `std.json.Stringify.value(v, options, writer)` — value FIRST, writer LAST. `std.json.parseFromSliceLeaky(T, alloc, s, .{ .ignore_unknown_fields = true })` accepts vendor extra fields; `std.json.Value.object.get(k)`.
- **`parseFromSliceLeaky` string fields ALIAS the input slice** — dupe the JSON first when the source (e.g. a zom `tx.get` string) dies before the parsed values.
- A JSON field named `error` (keyword) is declared `@"error": ?WireError = null` and read `parsed.@"error"`. Numeric-or-string wire fields: `?std.json.Value`.
- `std.time.epoch`: `getEpochDay().calculateYearDay()` → `calculateMonthDay()` → `.day_index` (0-based).

## Raw-mode TUI primitives (0.17)

- No Zig TUI library is ported to the Io interface; hand-roll: `std.posix.tcgetattr(0)` / `tcsetattr(0, .FLUSH, t)` with `t.lflag.{ECHO,ICANON,ISIG,IEXTEN}=false`, `t.iflag.{IXON,ICRNL,BRKINT}=false` (keep OPOST so `\n` renders), `t.cc[@intFromEnum(std.posix.V.MIN)] = 1`. **`std.posix.O.NONBLOCK` does not exist on Darwin** — define it per OS (macOS 0x4, Linux 0x800) and use `std.c.fcntl(0, std.posix.F.SETFL, flags | O_NONBLOCK)`; `std.c` has no `ioctl` — declare `extern "c" fn ioctl(fd, c_ulong, ...) c_int` and use `std.posix.T.IOCGWINSZ` with `std.posix.winsize`. Poll with `std.posix.read(0, &buf)` catching `error.WouldBlock`. Restore modes in a defer; emit `\x1b[?2004h/l` for bracketed paste.
- Key decoder: ESC prefixes everything, so a lone ESC is settled only on a poll with no bytes; `\r` = Enter, `\n` = Ctrl-J (ICRNL off); CSI = `\x1b[` + params (`0x30..0x3F`) + final (`0x40..0x7E`); `\x1b[200~`…`\x1b[201~` = paste.
- One process-wide streaming stdout writer shared by CLI and UI; one live line (`\r\x1b[K` + prompt/spinner), everything else scrolls. Agent on a worker thread + mutex-guarded event queue + `std.atomic.Value(bool)` interrupt (std has no Mutex in Thread.zig — use the project's, e.g. zom.Mutex); `Io.Threaded` is documented thread-safe.
- **Testing without a human**: give the UI a non-tty fallback (line-driven, `printf 'hi\n/quit\n' | app`) — and note a single pipe `read()` can deliver several lines, so the line reader must split at the first `\n` and carry the rest. For raw mode, drive a real pty from Python `pty.fork()` + `select`, detect idle by the prompt-redraw escape, and verify termios restoration by running `stty -a` in the same pty after exit. Do NOT redirect stdin from /dev/null inside the pty (it silently selects the fallback).
- A tool result's status must be IN its text: the model never sees a `failed` flag.
- Source edits containing escaped quotes (`\"` in Zig literals): use the `edit` tool; a Python heredoc inside a `codemode` JS template literal mangles `\\\"`.

## Testing

- `std.testing.tmpDir(.{})` needs no Io; db path via `allocPrintSentinel` (see removals #9); `tmp.cleanup()` takes no args.
- `zig build test --summary all` prints `run test cached` only for PASSING runs; `std.debug.print` goes to stderr — capture with `2>&1`. Crashed binaries hang the listen-mode runner (see build traps #3).

## Idioms that changed shape

- **fmt/print**: `std.fmt.comptimePrint` works in comptime error messages; `std.debug.print` for runtime tracing.
- **ZON (`build.zig.zon`)**: `.name` must be underscores (no `-`); fingerprints: paste any value, then replace with the one zig's error suggests; `.version` is the package version — keep it in sync with any `pub const version` in the root source.

## Cross-references

- zom-specific patterns (models, transactions, remote, protocol): `zom-runtime` skill.
- Keyboard firmware Zig: `zmk` skill; Godot GDExtension C++/Zig builds: `godot` skill; Zig→C-ABI DLL packaging: `zig-c-abi-dll` skill.
