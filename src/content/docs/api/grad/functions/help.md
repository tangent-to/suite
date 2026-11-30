---
title: "help"
---

> **help**(`name?`): `Promise`\<`string`\>

Defined in: [help.js:70](https://github.com/tangent-to/grad/blob/e8ace71a088ab6aee32dd95109d9c52a48b916e9/src/help.js#L70)

This package's documentation, for where the README is out of reach, such
as a notebook, and for coding assistants.

## Parameters

### name?

`string`

an export, such as `'compile'`

## Returns

`Promise`\<`string`\>

its declaration, options and examples; without
  `name`, the overview and a line per export

## Example

```ts
await help();           // overview and index
await help('compile');  // one export in full
```
