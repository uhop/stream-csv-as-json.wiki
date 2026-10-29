The main module returns a factory function, which produces instances of [Parser](V1-Parser) decorated with
[stream-json](https://www.npmjs.com/package/stream-json)'s [emit()](<https://github.com/uhop/stream-json/wiki/emit()>).

# Introduction

```js
const makeParser = require('stream-csv-as-json');
const fs = require('fs');

const pipeline = fs.createReadStream('sample.csv').pipe(makeParser());

let rowCounter = 0;
pipeline.on('startArray', () => ++rowCounter);
pipeline.on('end', console.log(`Found ${rowCounter} rows.`));
```

# API

The returned factory function takes one optional argument: [options](V1-Parser#constructoroptions), and returns a new instance of `Parser`.

The whole implementation of this function is very simple:

```js
const make = options => emit(new Parser(options));
```

## Static methods and properties

### `parser(options)`

It is set to [Parser.parser()](V1-Parser#parseroptions-and-makeoptions).

Note that instances produced with `parser()` are not decorated by [emit()](<https://github.com/uhop/stream-json/wiki/emit()>). You may want to use it in order
to avoid a possible overhead.

```js
const {parser} = require('stream-csv-as-json');
const fs = require('fs');

const pipeline = fs.createReadStream('sample.csv').pipe(parser());

let rowCounter = 0;
pipeline.on('data', data => data.name === 'startArray' && ++rowCounter);
pipeline.on('end', console.log(`Found ${rowCounter} rows.`));
```

### `Parser`

It is set to [Parser](V1-Parser).

Note that instances produced with `new Parser()` are not decorated by [emit()](<https://github.com/uhop/stream-json/wiki/emit()>). You may want to use it in
order to avoid a possible overhead.

```js
const {Parser} = require('stream-csv-as-json');
const fs = require('fs');

const pipeline = fs.createReadStream('sample.csv').pipe(new Parser());

let rowCounter = 0;
pipeline.on('data', data => data.name === 'startArray' && ++rowCounter);
pipeline.on('end', console.log(`Found ${rowCounter} rows.`));
```
