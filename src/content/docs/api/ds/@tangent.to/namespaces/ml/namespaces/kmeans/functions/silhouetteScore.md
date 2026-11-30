---
title: "silhouetteScore"
---

> **silhouetteScore**(`X`, `labels`): `number`

Defined in: [ml/kmeans.js:284](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/kmeans.js#L284)

Silhouette score for clustering quality: the mean of
`silhouette.silhouetteSamples`, as scikit-learn's `silhouette_score` (a row
alone in its cluster counts 0). Labels may be any values; 0 when there are
no rows or one cluster (where sklearn raises an error).

## Parameters

### X

`number`[][]

Data points

### labels

`number`[]

Cluster assignments

## Returns

`number`

Silhouette score (range: -1 to 1, higher is better)
