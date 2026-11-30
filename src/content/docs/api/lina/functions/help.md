---
title: "help"
---

> **help**(`name?`): `Promise`\<`string`\>

Defined in: [help.js:70](https://github.com/tangent-to/lina/blob/c15858b3a1898561513d669552f0e8c4b80cdd35/src/help.js#L70)

This package's documentation, for where the README is out of reach, such
as a notebook, and for coding assistants.

## Parameters

### name?

`string`

an export, such as `'solve'`

## Returns

`Promise`\<`string`\>

its declaration, options and examples; without
  `name`, the overview and a line per export

## Example

```ts
await help();           // overview and index
await help('solve');  // one export in full
```
