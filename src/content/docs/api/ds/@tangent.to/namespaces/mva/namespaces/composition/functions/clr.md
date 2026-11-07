---
title: "clr"
---

> **clr**(`mat`, `handleZeros?`, `delta?`): `any`[] \| `any`[][]

Defined in: [mva/composition.js:228](https://github.com/tangent-to/ds/blob/07fcd23a272e3f9af1f705b8ebe7010092ae1c5c/src/mva/composition.js#L228)

Centered log-ratio transformation (CLR)

## Parameters

### mat

`any`[] \| `any`[][]

Input compositional data (positive values)

### handleZeros?

`boolean` = `false`

If true, replace zeros before transform

### delta?

`number` \| `number`[]

Threshold for zeros, passed to [multiplicativeReplacement](multiplicativeReplacement.md)

## Returns

`any`[] \| `any`[][]

CLR-transformed data
