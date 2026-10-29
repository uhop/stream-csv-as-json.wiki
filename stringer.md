# stringer

`stringer` converts a CSV token stream back into CSV text. If [parser](parser) is analogous to `JSON.parse()`, then `stringer` is analogous to
`JSON.stringify()` — but for CSV.

`stringer(options)` is a factory function returning a flushable function for use in [stream-chain](https://www.npmjs.com/package/stream-chain) pipelines.

## Import

```js
import stringer from 'stream-csv-as-json/stringer.js';
```

For Web Streams, import from the browser-safe `/web` entry:

```js
import stringer from 'stream-csv-as-json/web/stringer.js';
```

## Usage

Round-trip a CSV file (parse and re-emit):

```js
import chain from 'stream-chain';
import {parser} from 'stream-csv-as-json';
import stringer from 'stream-csv-as-json/stringer.js';
import fs from 'node:fs';

chain([fs.createReadStream('input.csv'), parser(), stringer(), fs.createWriteStream('output.csv')]);
```

Value mode with smarter quoting:

```js
import fs from 'node:fs';

chain([
  fs.createReadStream('input.csv'),
  parser({packValues: true, streamValues: false}),
  stringer({useStringValues: true}),
  fs.createWriteStream('output.csv')
]);
```

## Options

All options are optional.

| Option            | Type    | Default  | Description                                                                          |
| ----------------- | ------- | -------- | ------------------------------------------------------------------------------------ |
| `useStringValues` | boolean | `false`  | Use `stringValue` tokens instead of streamed tokens                                  |
| `useValues`       | boolean | —        | Alias for `useStringValues`                                                          |
| `separator`       | string  | `','`    | Field separator, one or more characters                                              |
| `rowTerminator`   | string  | `'\r\n'` | Row terminator string. CRLF per RFC 4180; override with `'\n'` for Unix-style output |

## Modes

### Stream mode (default)

Consumes `startString`/`stringChunk`/`endString` tokens. **Always quotes** every field (wraps in `"`), escaping `"` as `""`. This is the safest mode — it
preserves all values exactly.

A surrogate pair split between two `stringChunk` tokens is written within one output string: the stringer holds a trailing high surrogate until the next chunk
or the closing quote. A sink that encodes each string on its own, such as a Node `fs.WriteStream`, then writes the character instead of two U+FFFD replacement
characters.

When `useStringValues` is `false`, `stringValue` tokens are ignored. This is the correct mode when the upstream emits both streamed and packed tokens (the
parser default).

### Value mode

When `useStringValues` is `true`, consumes `stringValue` tokens instead. **Quotes only when necessary** — when a field value contains the separator, `"`, `\r`,
or `\n`, or when it is the only field of its row and is empty. The parser reads a blank line as a row of no fields, so a row of one empty field is written as
`""`. This produces cleaner output but requires the upstream to emit packed values.

In value mode, streamed tokens (`startString`/`stringChunk`/`endString`) are ignored.

### Choosing a mode

| Parser options                            | Stringer options          | Result                                |
| ----------------------------------------- | ------------------------- | ------------------------------------- |
| `{}` (default)                            | `{}` (default)            | Stream mode — always-quoted output    |
| `{packValues: true, streamValues: false}` | `{useStringValues: true}` | Value mode — smart quoting            |
| `{packValues: false}`                     | `{}`                      | Stream mode — no packed values needed |

## Output format

- Fields are separated by the configured `separator` (default: `,`).
- Rows are terminated with the configured `rowTerminator` (default: `\r\n` per RFC 4180).
- Object tokens (`startObject`, `endObject`, `startKey`, `endKey`, `keyValue`) are silently ignored. However, `stringer` relies on `startArray`/`endArray` for
  row boundaries, so it is **not** designed for [as-objects](as‐objects) output — use it directly after the parser.

## API summary

| Name                            | Returns                         | Description                                |
| ------------------------------- | ------------------------------- | ------------------------------------------ |
| `stringer(options)`             | flushable function              | For use in `chain()`                       |
| `stringer.asStream(options)`    | Node Duplex stream              | Writable: object mode, Readable: text mode |
| `stringer.asWebStream(options)` | Web `{readable, writable}` pair | Web Streams substrate                      |
