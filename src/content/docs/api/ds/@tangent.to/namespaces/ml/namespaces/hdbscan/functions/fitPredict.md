---
title: "fitPredict"
---

> **fitPredict**(`X`, `options?`): `number`[]

Defined in: [ml/hdbscan.js:740](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/hdbscan.js#L740)

Fit HDBSCAN and return the labels only.

## Parameters

### X

`any`

Data, as for `fit`.

### options?

`any` = `{}`

HDBSCAN options, as for `fit`.

## Returns

`number`[]

Cluster labels, -1 for noise.
