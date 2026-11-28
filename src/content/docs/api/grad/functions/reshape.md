---
title: "reshape"
---

> **reshape**(`aIn`, `shape`): `Var`

Defined in: [ops.js:947](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/ops.js#L947)

Reinterpret a tensor's shape without moving data. Row-major order is
preserved, so a length-6 vector becomes a 2×3 matrix reading left to right,
top to bottom. The adjoint is the identity — only the shape label changes.

The everyday use is packing a flat parameter vector, which is what an
optimizer or a sampler hands you, into the matrix a model is written in.

A batch of sequences moves between `[n, T, F]`, `[n, T·F]` and `[n·T, F]`
the same way: the second is what a dense layer reads, the third what lets
one matmul apply a weight matrix to every time step of every sequence.

## Parameters

### aIn

`any`

### shape

`number`[]

positive integers holding the same element count

## Returns

`Var`
