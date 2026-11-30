---
title: "help"
---

> **help**(`name?`): `Promise`\<`string`\>

Defined in: [help.js:70](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/help.js#L70)

This package's documentation, for where the README is out of reach, such
as a notebook, and for coding assistants.

## Parameters

### name?

`string`

an export, such as `'stats.GLM'`, or its last part, `'GLM'`

## Returns

`Promise`\<`string`\>

its declaration, options and examples; without
  `name`, the overview and a line per export

## Example

```ts
await help();           // overview and index
await help('GLM');  // one export in full
```
