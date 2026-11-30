---
title: "plotClusterStability"
---

> **plotClusterStability**(`model`, `options?`): `any`

Defined in: [plot/plotHDBSCAN.js:286](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/plotHDBSCAN.js#L286)

Stability of each selected cluster, as bars.

## Parameters

### model

`any`

Fitted HDBSCAN model (or result of `ml.hdbscan.fit`).

### options?

Visualization options.

#### height?

`number` = `400`

Plot height.

#### width?

`number` = `600`

Plot width.

## Returns

`any`

Plot specification; `.show(Plot)` renders it.
