# parser

The parser is the core of the package. It consumes CSV text and produces a stream of `{name, value}` tokens using a SAX-inspired protocol compatible with
[stream-json](https://www.npmjs.com/package/stream-json).

`parser(options)` is a factory function returning a flushable function for use in [stream-chain](https://www.npmjs.com/package/stream-chain) pipelines. It is
composed with `fixUtf8Stream()` to handle split multi-byte characters at chunk boundaries.

## Import

```js
import parser from 'stream-csv-as-json/parser.js';
```

Or via the main module:

```js
import {parser} from 'stream-csv-as-json';
```

For Web Streams, import from the browser-safe `/web` entry (no `node:*`):

```js
import parser from 'stream-csv-as-json/web/parser.js';
```

## Usage

As a function in a `chain()` pipeline:

```js
import chain from 'stream-chain';
import fs from 'node:fs';

const pipeline = chain([fs.createReadStream('data.csv'), parser()]);

pipeline.on('data', token => console.log(token.name, token.value));
```

As a Node.js Duplex stream:

```js
import fs from 'node:fs';

fs.createReadStream('data.csv')
  .pipe(parser.asStream())
  .on('data', token => console.log(token.name, token.value));
```

As a Web `TransformStream` (browser or any Web Streams runtime):

```js
import {chain} from 'stream-chain/web';
import parser from 'stream-csv-as-json/web/parser.js';

const pipeline = chain([response.body, parser()]);
for await (const token of pipeline.readable) console.log(token.name, token.value);
```

Pass the response bytes straight to the parser: it decodes UTF-8 and drops one leading byte-order mark itself. A `TextDecoderStream` in front drops a second
one.

## Options

All options are optional.

| Option          | Type    | Default | Description                                             |
| --------------- | ------- | ------- | ------------------------------------------------------- |
| `packStrings`   | boolean | `true`  | Emit `stringValue` tokens with the complete field value |
| `packValues`    | boolean | —       | Alias for `packStrings`                                 |
| `streamStrings` | boolean | `true`  | Emit `startString`/`stringChunk`/`endString` tokens     |
| `streamValues`  | boolean | —       | Alias for `streamStrings`                               |
| `separator`     | string  | `','`   | Field separator, one or more characters                 |
| `ignoreBOM`     | boolean | `false` | Keep a leading byte-order mark instead of dropping it   |

The parser is built for CSV (comma) and TSV (tab); other separators, including longer ones, work as extras.

If `packStrings` is `false`, `streamStrings` is forced to `true` — at least one representation must be emitted.

### Option resolution

Both `packValues`/`packStrings` and `streamValues`/`streamStrings` follow the same pattern: the generic alias (`packValues`, `streamValues`) is applied first,
then the specific option (`packStrings`, `streamStrings`) overrides it.

| Supplied options                             | `packStrings` | `streamStrings` |
| -------------------------------------------- | ------------- | --------------- |
| `{}`                                         | `true`        | `true`          |
| `{packValues: false}`                        | `false`       | `true`          |
| `{packValues: false, packStrings: true}`     | `true`        | `true`          |
| `{packStrings: true, streamStrings: false}`  | `true`        | `false`         |
| `{packStrings: false, streamStrings: false}` | `false`       | `true`          |

## Token stream

The parser produces a stream of `{name, value}` tokens using the **same protocol as `stream-json`**. This means the output is fully compatible with
`stream-json` utilities — you can use filters, streamers, and other components downstream.

Each row is represented as an array of string values:

```
startArray
  startString → stringChunk* → endString → stringValue?
  startString → stringChunk* → endString → stringValue?
  ...
endArray
```

Three configurations are supported:

1. **Default** (`packStrings: true, streamStrings: true`): `startString`, 0+ `stringChunk`, `endString`, then `stringValue`.
2. **Pack only** (`packStrings: true, streamStrings: false`): `stringValue` only.
3. **Stream only** (`packStrings: false`): `startString`, 0+ `stringChunk`, `endString` only.

## CSV parsing rules

- Follows [RFC 4180](http://tools.ietf.org/html/rfc4180).
- Quoted fields: `""` escapes to `"`, embedded separators and newlines are preserved.
- Row terminator acceptance is lenient — CRLF (RFC 4180), LF, and bare CR all work.
- A separator can be several characters long, such as `||`. An unquoted field may hold its characters, but not the whole separator. Where the text next to a
  separator makes the split ambiguous (`a|||b` with `||`), the earliest separator wins (`a`, then `|b`). Choosing the separator makes that ambiguity yours:
  quote a field that ends with the separator's first characters.
- One leading byte-order mark (`U+FEFF`) is dropped, whether the input is bytes or strings, unless `ignoreBOM` is set. A second `U+FEFF` stays in the first
  field.
- A surrogate pair is never split between two `stringChunk` tokens. A sink that encodes each chunk on its own, such as a Node `fs.WriteStream`, writes the
  character instead of two U+FFFD replacement characters.
- The value state takes a `charCodeAt` whole-field fast path (unquoted and quoted fields whose terminator is already buffered), falling back to the sticky-regex
  (`/y` flag) machine for cross-chunk, empty-field, and multi-char-separator cases. Each parser instance owns its own pattern set.

## Errors

The parser throws on malformed quoted values:

- `"Parser cannot parse input: expected a quoted value"` — input ends mid-quote (unterminated quoted field).
- `"Parser cannot parse input: unexpected character after a quoted value"` — content other than the separator, CR, LF, or another `"` appears immediately after
  a closing `"`.

Errors propagate through `stream-chain` as a normal stream `'error'` event.

## API summary

| Name                          | Returns                         | Description                           |
| ----------------------------- | ------------------------------- | ------------------------------------- |
| `parser(options)`             | flushable function              | For use in `chain()`                  |
| `parser.asStream(options)`    | Node Duplex stream              | Writable: text, Readable: object mode |
| `parser.asWebStream(options)` | Web `{readable, writable}` pair | Web Streams substrate                 |
| `csvParser(options)`          | flushable function              | The tokenizer without UTF-8 decoding  |

> `.asWebStream` is attached on the Node entry too; the `/web` entry carries only `.asWebStream`. The `/core` entry (`stream-csv-as-json/core/parser.js`) is the
> substrate-free factory with no adapters.

### csvParser

`csvParser(options)` is a named export of every parser entry (`stream-csv-as-json/parser.js`, `stream-csv-as-json/web/parser.js`, and
`stream-csv-as-json/core/parser.js`). It is the tokenizer that `parser()` runs behind stream-chain's `fixUtf8Stream()`, which decodes bytes and drops the
byte-order mark. `csvParser()` consumes strings only, and a leading byte-order mark stays in the first field (`ignoreBOM` has no effect on it). Use it behind a
stage that already decodes the input, as [parseFile](file-components#parsefile) does.

```js
import {csvParser} from 'stream-csv-as-json/parser.js';
```
