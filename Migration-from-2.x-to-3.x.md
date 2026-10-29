# Migration from 2.x to 3.x

Version 3.0 makes the package **ESM-only** (Node.js 22+), adds **Web Streams** support, and rebases on `stream-chain` 4.x / `stream-json` 3.x. The token
protocol and component APIs are unchanged — most code keeps working after updating your import (or `require`) shapes and your Node.js floor.

## Breaking changes

### 1. ESM-only package

The package is now `"type": "module"` — its source is ESM. ESM consumers just use `import`:

```js
import {parser} from 'stream-csv-as-json';
import asObjects from 'stream-csv-as-json/as-objects.js';
```

**CommonJS consumers can still `require()` it** on **Node.js ≥ 22.12**, where `require(ESM)` is unflagged (it's behind `--experimental-require-module` on Node
22.0–22.11). `require()` returns the module namespace, and because every default export has a named-export mirror, you destructure the named exports:

```js
// 2.x: bare-callable default — NO LONGER this shape
const make = require('stream-csv-as-json'); // 3.x: this is the namespace object, not a function

// 3.x: destructure the named exports (require(ESM))
const {make, parser} = require('stream-csv-as-json');
const {stringer} = require('stream-csv-as-json/stringer.js');
```

`require(ESM)` needs a fully synchronous module graph (no top-level `await`) — this package and its dependencies qualify. To skip the
`--experimental-require-module` flag on Node 22.0–22.11 (or to cover a future async-graph case), use dynamic `import()` instead — it needs no flag:

```js
const {make, parser} = await import('stream-csv-as-json');
```

### 2. Node.js 22+

The Node.js floor moves from 14+ to **22+**, matching `stream-chain` 4.x. There is no transpiled fallback.

### 3. Dependency majors

`stream-chain` is now `^4.2.2` and `stream-json` is `^3.3.0`. If you import these directly alongside `stream-csv-as-json`, review their own migration notes — in
particular, `stream-chain` 4.x splits into `stream-chain` (Node), `stream-chain/web`, and `stream-chain/core` subpaths.

## No change required

- **Token protocol** — identical (`startArray`, `stringValue`, `keyValue`, …).
- **Component options** — `parser`, `asObjects`, and `stringer` options are unchanged.
- **`.asStream()`** — still returns a Node.js `Duplex`; existing pipelines work as-is.
- **`.withParser()` / `.withParserAsStream()`** — unchanged.

## New in 3.x

### Web Streams

Every component now also runs on Web Streams. Import the browser-safe `/web` entry and use `.asWebStream()` (or let `stream-chain/web`'s `chain()` wrap the
factory):

```js
import {chain} from 'stream-chain/web';
import parser from 'stream-csv-as-json/web/parser.js';
import asObjects from 'stream-csv-as-json/web/as-objects.js';

const response = await fetch('/data.csv');
const pipeline = chain([response.body.pipeThrough(new TextDecoderStream()), parser(), asObjects()]);

for await (const token of pipeline.readable) {
  if (token.name === 'endObject') console.log('row');
}
```

The `/web` entry pulls in no `node:*` and is browser-safe. `asObjects` adds `.withParserAsWebStream()`.

### Substrate-free `/core` entry

`stream-csv-as-json/core/parser.js` (and the other `/core/*` paths) export the bare factory with no `.asStream` / `.asWebStream` adapters — useful when you
compose pipelines yourself.

### Discriminated-union token types

TypeScript users get tighter types: `parser.Token` and `asObjects.AsObjectsToken` are discriminated unions over `name`, so `switch (token.name)` narrows
`token.value` per arm. Code that treated `token.value` as always-present `string | undefined` may need to narrow on `token.name` first.

## See also

- [Release notes](Release-notes)
- [Home](Home)
