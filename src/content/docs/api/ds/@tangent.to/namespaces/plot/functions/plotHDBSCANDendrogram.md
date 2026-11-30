---
title: "plotHDBSCANDendrogram"
---

> **plotHDBSCANDendrogram**(`model`, `options?`): `any`

Defined in: [plot/plotHDBSCAN.js:170](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/plotHDBSCAN.js#L170)

Single-linkage tree of the mutual reachability distances, as a dendrogram
specification for the dendrogram renderers (same shape as `plotHCA`).

## Parameters

### model

`any`

Fitted HDBSCAN model (or result of `ml.hdbscan.fit`).

### options?

Visualization options.

#### height?

`number` = `400`

Plot height.

#### orientation?

`string` = `'vertical'`

'vertical' or 'horizontal'.

#### width?

`number` = `640`

Plot width.

## Returns

`any`

Dendrogram specification; `.show(renderer)` renders it.
