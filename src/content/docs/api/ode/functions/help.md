---
title: "help"
---

> **help**(`name?`): `Promise`\<`string`\>

Defined in: [help.js:70](https://github.com/tangent-to/ode/blob/f55f6f2aca1f6abc1806494acf059327d1603d02/src/help.js#L70)

This package's documentation, for where the README is out of reach, such
as a notebook, and for coding assistants.

## Parameters

### name?

`string`

an export, such as `'rk45'`

## Returns

`Promise`\<`string`\>

its declaration, options and examples; without
  `name`, the overview and a line per export

## Example

```ts
await help();           // overview and index
await help('rk45');  // one export in full
```
