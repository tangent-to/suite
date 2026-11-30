---
title: "help"
---

> **help**(`name?`): `Promise`\<`string`\>

Defined in: [help.js:70](https://github.com/tangent-to/sem/blob/2f3dd4bb1e65673e6608a0b40a5a8eb8c2314d22/src/help.js#L70)

This package's documentation, for where the README is out of reach, such
as a notebook, and for coding assistants.

## Parameters

### name?

`string`

an export, such as `'cfa'`

## Returns

`Promise`\<`string`\>

its declaration, options and examples; without
  `name`, the overview and a line per export

## Example

```ts
await help();           // overview and index
await help('cfa');  // one export in full
```
