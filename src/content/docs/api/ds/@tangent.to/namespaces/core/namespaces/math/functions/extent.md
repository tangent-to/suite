---
title: "extent"
---

> **extent**(`arr`, `options?`): \[`number`, `number`\]

Defined in: [core/math.js:319](https://github.com/tangent-to/ds/blob/07fcd23a272e3f9af1f705b8ebe7010092ae1c5c/src/core/math.js#L319)

Compute the extent (min and max) of an array

## Parameters

### arr

`number`[]

Array of numbers

### options?

`any` = `{}`

Options { naOmit: boolean }

## Returns

\[`number`, `number`\]

[min, max] extent or [NaN, NaN] if empty

## Example

```ts
extent([3, 1, 4, 1, 5, 9]) // [1, 9]
extent([42]) // [42, 42]
extent([]) // [NaN, NaN]
```
