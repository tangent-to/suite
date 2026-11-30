---
title: "plotCondensedTree"
---

> **plotCondensedTree**(`model`, `options?`): `any`

Defined in: [plot/plotHDBSCAN.js:102](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/plotHDBSCAN.js#L102)

Condensed cluster tree as an Observable Plot specification: a box per
cluster spanning the lambda (1 / distance) range over which it exists, as
wide as its size at birth, with the selected clusters highlighted.

## Parameters

### model

`any`

Fitted HDBSCAN model (or result of `ml.hdbscan.fit`).

### options?

Visualization options.

#### height?

`number` = `600`

Plot height.

#### showStability?

`boolean` = `true`

Label the selected clusters with their stability.

#### width?

`number` = `800`

Plot width.

## Returns

`any`

Plot specification; `.show(Plot)` renders it.
