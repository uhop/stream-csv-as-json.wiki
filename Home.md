# Dashboard

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]
[![TypeScript definitions on DefinitelyTyped][definitelytyped-img]][definitelytyped-url]

[![Known Vulnerabilities][snyk-img]][snyk-url]
[![Dependencies][deps-img]][deps-url]
[![devDependencies][dev-deps-img]][dev-deps-url]

[npm-img]:      https://img.shields.io/npm/v/stream-csv-as-json.svg
[npm-url]:      https://npmjs.org/package/stream-csv-as-json
[deps-img]:     https://img.shields.io/david/uhop/stream-csv-as-json.svg
[deps-url]:     https://david-dm.org/uhop/stream-csv-as-json
[dev-deps-img]: https://img.shields.io/david/dev/uhop/stream-csv-as-json.svg
[dev-deps-url]: https://david-dm.org/uhop/stream-csv-as-json?type=dev
[definitelytyped-img]: https://img.shields.io/badge/DefinitelyTyped-.d.ts-blue.svg
[definitelytyped-url]: https://definitelytyped.org
[node-ci-img]:  https://github.com/uhop/stream-csv-as-json/workflows/Node.js%20CI/badge.svg?branch=master
[node-ci-url]:  https://github.com/uhop/stream-csv-as-json/actions?query=workflow%3A%22Node.js+CI%22
[snyk-img]:     https://snyk.io/test/github/uhop/stream-csv-as-json/badge.svg?targetFile=package.json
[snyk-url]:     https://snyk.io/test/github/uhop/stream-csv-as-json?targetFile=package.json

# About

`stream-csv-as-json` is a minimal micro-library, which provides a set of light-weight stream components to process huge CSV files with a minimal memory footprint. It is a companion library for [stream-json](https://www.npmjs.com/package/stream-json), fully compatible with it, and can use advanced features provided by that library.

It can:

* Parse CSV files compliant with [RFC 4180: Common Format and MIME Type for Comma-Separated Values (CSV) Files](http://tools.ietf.org/html/rfc4180).
  * Properly handles values with newlines in them.
  * Supports a relaxed definition of "newline".
  * Supports a customizable separator.
* Parse CSV files far exceeding available memory.
  * Even individual primitive data items (strings) can be streamed piece-wise.
  * Processing humongous files can take minutes and even hours. Shaving even a microsecond from each operation can save a lot of time waiting for results. That's why all `stream-csv-as-json` and `stream-json` components were meticulously optimized.
    * See [Performance](Performance) for hints on speeding pipelines up.
* Stream using a SAX-inspired event-based API.
* Provide utilities to handle huge database dumps.
* Follows conventions of a no-dependency micro-library [stream-chain](https://www.npmjs.com/package/stream-chain).

It was meant to be a set of building blocks for data processing pipelines organized around CSV, JSON and JavaScript objects. Users can easily create their own "blocks" using provided facilities.

# Documentation

This is an overview, which can be used as a cheat sheet. Click on individual components to see a detailed API documentation with examples.

## The main module

[The main module](Main-module) returns a factory function, which produces instances of [Parser](wiki/Parser) decorated with [emit()](https://github.com/uhop/stream-json/wiki/emit()).

## `Parser`

The heart of the package is [Parser](wiki/Parser) &mdash; a streaming CSV parser, which consumes text and produces a stream of tokens.

```js
const {parser} = require('stream-csv-as-json');
const pipeline = fs.createReadStream('data.csv').pipe(parser());
```

Each row is logically represented by [JSON tokens](Parser#stream-of-tokens) as an array of string values.

A stream produced by the CSV parser is compliant with the JSON token stream. All data processing facilities of [stream-json](https://www.npmjs.com/package/stream-json) can be used on it: filters, streamers, and so on.

## Essentials

Classes and functions to make streaming data processing enjoyable:

* [Stringer](wiki/Stringer) is a [Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform) stream. It receives a token stream and converts it to the CSV format. It is very useful when you want to edit a stream with filters and a custom code, and save it back to a file.
  ```js
  const {stringer} = require('stream-csv-as-json/Stringer');
  const {pick}     = require('stream-json/filters/Pick');

  chain([
    fs.createReadStream('data.csv.gz'),
    zlib.createGunzip(),
    parser(),
    pick({filter: 'data'}),
    stringer(),
    zlib.Gzip(),
    fs.createWriteStream('edited.csv.gz')
  ]);
  ```
* [AsObjects](AsObjects) is a [Transform](https://nodejs.org/api/stream.html#stream_class_stream_transform) stream. It consumes a stream produced by `Parser` (a row as an array of string values), uses the first row as a header, and reformats array as objects using header values as keys for corresponding fields.
  ```js
  const {asObjects} = require('stream-csv-as-json/AsObjects');

  chain([
    fs.createReadStream('data.csv.gz'),
    zlib.createGunzip(),

    // data:
    // a,b,c
    // 1,2,3

    parser(),

    // ['a', 'b', 'c']
    // ['1', '2', '3']

    asObjects()

    // {a: '1', b: '2', c: '3'}
  ]);
  ```

## Advanced use

### Performance tuning

Performance considerations are discussed in a separate document dedicated to [Performance](Performance).

## Credits

The test file `tests/sample.csv.gz` is `Master.csv` from [Lahman’s Baseball Database 2012](http://seanlahman.com/baseball-archive/statistics/). The file is copyrighted by Sean Lahman. It is used here under a Creative Commons Attribution-ShareAlike 3.0 Unported License. In order to test all features of the CSV parser, the file was minimally modified: row #1000 has a CRLF inserted in a value, row #1001 has a double quote inserted in a value, then the file was compressed by gzip.
