---
title: "slice"
---

> **slice**(`aIn`, `start`, `size`): `Var`

Defined in: [ops.js:980](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/ops.js#L980)

Extract a contiguous block along every axis — the differentiable form of
`rows.slice(...).map((r) => r.slice(...))`, at any rank.

A structural equation model needs it: Σ is built over latent AND observed
variables, then only the observed block is compared with the data. A
recurrent network needs it too: one time step of `[n, T, F]` is
`slice(x, [0, t, 0], [n, 1, F])`.

The adjoint adds into the parent's gradient in place rather than returning
a dense buffer the size of the parent: T time-step slices of one batch
would otherwise cost O(T²) in the reverse pass.

## Parameters

### aIn

`any`

### start

`number`[]

starting index per axis

### size

`number`[]

extent per axis

## Returns

`Var`
