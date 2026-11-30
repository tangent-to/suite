---
title: "plotSilhouette"
---

> **plotSilhouette**(`options?`, `layout?`): `any`

Defined in: [plot/plotSilhouette.js:79](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/plotSilhouette.js#L79)

Silhouette plot: a bar per sample and the average per cluster, as a plot
specification; `.show(Plot)` renders it with Observable Plot.

## Parameters

### options?

`{ data, labels }`, or precomputed `{ samples }`

#### clusters?

`any`[]

Precomputed `ml.silhouette.silhouetteByCluster()`

#### data?

`any`[]

Data matrix used to compute silhouette scores

#### labels?

`any`[]

Cluster labels for each observation

#### samples?

`any`[]

Output from ml.silhouette.silhouetteSamples()

#### sorted?

`boolean`

With `data`: sort samples by silhouette, descending

### layout?

#### clusterInsetHeight?

`number` = `160`

#### clusterInsetWidth?

`number` = `160`

#### height?

`number` = `420`

#### maxSilhouette?

`number` = `1`

Axis maximum

#### minSilhouette?

`number` = `-1`

Axis minimum

#### showAverageLines?

`boolean` = `true`

#### width?

`number` = `720`

## Returns

`any`

Plot specification with a `show(Plot)` method
