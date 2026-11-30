---
title: "createRng"
---

> **createRng**(`seed?`): [`Rng`](../interfaces/Rng.md)

Defined in: [rng.js:20](https://github.com/tangent-to/proba/blob/eb5bb0852f168aa40ddd27a48748cc7f179485b5/src/rng.js#L20)

Create a seeded random number generator, the `rng` that `sample` and
`sampleN` take.

xoshiro128** seeded through splitmix32: deterministic across platforms,
fast, and good enough for statistical simulation (not for cryptography).

`getState()` returns the generator's position as plain JSON data, and
`setState(state)` puts a generator there, so a long computation (a training
run) can stop, be saved, and resume drawing exactly where it left off.

## Parameters

### seed?

`number` = `...`

any number, reduced to an unsigned
  32-bit integer (`seed >>> 0`)

## Returns

[`Rng`](../interfaces/Rng.md)

`{ float, int, normal, seed, getState, setState }`

## Example

```ts
const rng = createRng(42);
rng.float();                          // 0.15377165154351735
normal.sampleN({ mu: 0, sigma: 1 }, rng, 1000); // 1000 draws, the same on every run
```
