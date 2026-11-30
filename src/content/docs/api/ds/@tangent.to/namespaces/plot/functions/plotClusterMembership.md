---
title: "plotClusterMembership"
---

> **plotClusterMembership**(`model`, `data?`, `options?`): `any`

Defined in: [plot/plotHDBSCAN.js:225](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/plotHDBSCAN.js#L225)

Cluster membership: a scatter of the first two coordinates coloured by
cluster, opacity the membership probability; without data, a bar per point.

## Parameters

### model

`any`

Fitted HDBSCAN model (or result of `ml.hdbscan.fit`).

### data?

`any`[] \| `number`[][]

Data the model was fitted on (rows or records).

### options?

Visualization options.

#### columns?

`string`[] = `...`

Record fields to plot.

#### height?

`number` = `480`

Plot height.

#### showNoise?

`boolean` = `true`

Show noise points.

#### width?

`number` = `720`

Plot width.

## Returns

`any`

Plot specification; `.show(Plot)` renders it.
