## 3.0.0

**ESM-only, Node.js 22+.** The package is now `"type": "module"` and the Node.js floor moves to 22 (matching `stream-chain` 4.x). Source and tests use `import`
with explicit `.js` extensions. CommonJS consumers can still `require()` it on Node ≥ 22.12 (`require(ESM)`), destructuring the named exports — see the
[migration guide](Migration-from-2.x-to-3.x).

**Web Streams support.** Every component now runs on both substrates. Alongside `.asStream()` (Node.js `Duplex`), each factory exposes `.asWebStream()` (a Web
`TransformStream`-shaped `{readable, writable}` pair). A new browser-safe entry, `stream-csv-as-json/web` (and `/web/*` subpaths), pulls in no `node:*` (the
`tests/web/` suite runs under Node, Bun, and Deno on their native Web Streams). `asObjects` also gains `.withParserAsWebStream()`.

**Three-substrate source layout.** Following the `stream-json` 3.x architecture, the implementation is split into substrate-free factories under `src/core/`
(importing only `stream-chain/core`), thin Node wrappers under `src/`, and Web wrappers under `src/web/`. The `exports` map now exposes `.`, `./web`, and `./*`
— so `stream-csv-as-json/core/parser.js`, `/web/parser.js`, etc. all resolve.

**Rebased on the new majors.** `stream-chain ^4.2.2` (ESM, Web Streams, Node 22 floor) and `stream-json ^3.3.0`. Core primitives (`flushable`, `gen`, `many`,
`none`) now come from `stream-chain/core`; `asStream` from `stream-chain`, `asWebStream` from `stream-chain/web`.

**Discriminated-union token types.** `parser.Token` and `asObjects.AsObjectsToken` are now discriminated unions over `name` — narrowing on `token.name` in a
`switch` tightens `token.value` per arm, replacing the previous loose `{name: string, value?: string}`.

**Tooling.** Tests restructured into `tests/node/` and `tests/web/` (the latter mirror the node suites and run under Node, Bun, and Deno via native Web
Streams). Added `test:deno` and `bench` scripts. The npm tarball now ships only consumer-facing files (`src`, `LICENSE`, `README.md`, `llms.txt`,
`llms-full.txt`) — `AGENTS.md` / `ARCHITECTURE.md` are authoring-side and excluded.

**File-edge components (Node).** New `stream-csv-as-json/file/parser.js` (`parseFile`) and `/file/stringer.js` (`stringerToFile`) turn a file path into a CSV
token stream and back, composing stream-chain's async block reader/writer with the core parser/stringer. Drive them with `pipe` + `drain` from
`stream-chain/utils`. See [file components](file-components).

**Faster parser.** The value state takes a `charCodeAt` whole-field fast path (unquoted and quoted-with-`""` fields whose terminator is already buffered),
falling back **verbatim** to the sticky-regex machine for cross-chunk, empty-field, row-terminator, and multi-char-separator cases. Structural tokens are now
module-level singletons. ~1.3–2.4× faster on representative CSV (most on the pack-only / stream-only modes) with no token regressions — the token vocabulary and
assembled values are unchanged (an unquoted field now emits a single `stringChunk` instead of the old char-then-rest split; stream-chunk granularity is not part
of the protocol contract).

See [Migration from 2.x to 3.x](Migration-from-2.x-to-3.x) for an upgrade guide.

## 2.1.0 (2026-05-11)

**Configurable row terminator** on `stringer` via the new `rowTerminator` option (default `'\r\n'` per RFC 4180; pass `'\n'` for Unix-style output).

**`asObjects` header auto-detection** — the header collector now handles every parser configuration without an explicit option. Previously, pairing
`parser({streamStrings: false})` with `asObjects()` silently produced `field0`, `field1`, … keys because the default collector only read stream tokens; the
upstream `stringValue` events were ignored. The collector is now mode-agnostic: it captures from stream tokens (`startString` / `stringChunk` / `endString`)
when those are emitted, and falls back to `stringValue` otherwise. The legacy `useStringValues` / `useValues` options are kept for backward compatibility but
are documented and typed as deprecated no-ops.

**Parser hardening** — three behavior changes:

- **Strict on malformed quoted values.** Previously, content following a closing `"` before the next separator/newline (e.g., `"a"b,c`) silently stalled the
  state machine and the bytes were dropped on flush. The parser now throws `"Parser cannot parse input: unexpected character after a quoted value"` at the
  unexpected byte, matching the existing `"expected a quoted value"` error for unterminated quotes. Errors propagate through `stream-chain` as the standard
  `'error'` event.
- **UTF-8 BOM stripping.** A leading `U+FEFF` at the very start of the input is consumed silently — Windows-exported CSVs no longer contaminate the first
  field's value.
- **Bare-CR row terminators accepted.** Documented as Mac-classic; the parser already handled CRLF and LF, the bare-CR case is now explicit in tests and docs.

**Stream `parser.asStream` writability fixed.** Now declares `writableObjectMode: false` (text in) / `readableObjectMode: true` (tokens out), matching the typed
contract and matching the sister components. Previously fell through to stream-chain's `objectMode: true` default on both sides, which measured backpressure in
chunks rather than bytes — wrong-shaped for text input.

**Per-parser regex pattern set.** The sticky-regex pattern set was shared across all default-separator parser instances via a module-level constant. The new
code builds a fresh pattern set per parser. Single-threaded Node makes the previous sharing safe in practice (each `lastIndex = X; .exec()` is atomic per call),
but the shared-mutable-state invariant was fragile. Cost: a handful of regex objects per parser.

**Dependencies and tooling.** Bumped to `stream-chain ^3.6.2`, `@types/node ^25.7.0`, `prettier ^3.8.3`, `tape-six ^1.9.0`, `tape-six-proc ^1.2.9`,
`typescript ^6.0.3`. Added the fleet-standard dual-tsconfig setup: `tsconfig.check.json` lints `src/**/*.js` for unused locals / parameters / undeclared refs
via `tsc --project`, wired into `npm run js-check` and CI alongside `ts-check`. CI matrix refreshed to Node 22 / 24 / 26 (dropped just-EOL'd Node 20 and
near-EOL Node 25); workflow `permissions: contents: read` moved to top level. Tarball now ships `AGENTS.md` and `ARCHITECTURE.md` for downstream AI-tool
discovery.

**Stringer cleanup.** Removed an unreachable defensive check (`if (skip) return none;` in the value-mode `stringValue` arm — the parser never emits
`stringValue` between `startString` and `endString`, so the guard never fired). Braced two `case` blocks that declared `let` to keep the bindings properly
scoped.

**Wiki and docs updated** for the auto-detect, throws, BOM, lenient row terminators, and `rowTerminator`. Test suite expanded from 48 to 57 cases
(mixed-line-endings input, regex-special separator escaping, blank-line behavior pin, BOM stripping, malformed-quote and unterminated-quote throws,
`rowTerminator` round-trip for both stringer modes, F1 regression for `parser({streamStrings: false}) + asObjects()`); type-test grew to cover the new
`rowTerminator` option.

**Custom-separator escape tightened.** The regex that escapes user-supplied separators for embedding into the parser/stringer patterns used overly broad
character ranges (`/[#-.]|[[-^]|[?|{}]/g`) that pulled in non-metacharacters like `#`, `%`, `&`, `'`, `,`. The over-escape was benign — `\#` is still `#` to the
regex engine — but CodeQL's `js/overly-large-range` rule flagged it, and the cleaner replacement is a precise metacharacter list (`/[.*+?^${}()|[\]\\]/g`). No
observable behavior change.

## Earlier releases

- 2.0.1 — Added direct dependency on `stream-chain`. Documentation updates.
- 2.0.0 — Major rewrite: functional API (stream-chain 3.x), source in `src/`, TypeScript declarations, tape-six tests. See
  [Migration guide](Migration-from-1.x-to-2.x).
- 1.0.5 — Technical release: updated deps.
- 1.0.4 — Technical release: updated deps.
- 1.0.3 — Technical release: updated deps.
- 1.0.2 — Technical release: updated deps, updated license's year.
- 1.0.1 — Minor readme tweaks, added TypeScript typings and the badge.
- 1.0.0 — The first 1.0 release.
