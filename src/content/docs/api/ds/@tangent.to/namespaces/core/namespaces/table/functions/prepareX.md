---
title: "prepareX"
---

> **prepareX**(`__namedParameters?`): `object`

Defined in: [core/table.js:505](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L505)

Prepare feature matrix X from table-like data.
Supports optional categorical encoding:
  prepareX({ columns, data, naOmit = true, encode = null, encoders = null })

encode can be:
  - null/false: no encoding (default)
  - true: auto-label encode any non-numeric columns
  - { colName: 'label' | 'onehot' } mapping per-column
encoders allows you to reuse previously fitted encoders per column.

Returns:
  { X, columns, n, rows, encoders } where encoders is a mapping of column->encoder used

## Parameters

### \_\_namedParameters?

#### encode?

`any` = `null`

#### encoders?

`any` = `null`

## Returns

`object`

### columns

> **columns**: `any`[] = `finalColumnNames`

### encoders

> **encoders**: `object` = `resolvedEncoders`

### n

> **n**: `number` = `X.length`

### rows

> **rows**: `any`[] = `preFiltered`

### sourceLength

> **sourceLength**: `number` = `rows.length`

### validIndices

> **validIndices**: `any`[]

### X

> **X**: `any`[][]
