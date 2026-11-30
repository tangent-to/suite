---
title: "fit"
---

> **fit**(`X`, `options?`): `any`

Defined in: [ml/hdbscan.js:679](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/ml/hdbscan.js#L679)

Fit HDBSCAN.

## Parameters

### X

`any`

Numeric rows (n samples × p features), a Matrix,
  an array of records, or a declarative `{ data, columns, omit_missing }` object.

### options?

HDBSCAN options.

#### allowSingleCluster?

`boolean`

Whether the root may be the only cluster.

#### alpha?

`number`

Distances are divided by alpha in the mutual reachability.

#### clusterSelectionEpsilon?

`number`

Clusters split below this distance are merged.

#### clusterSelectionMethod?

`string`

'eom' (excess of mass) or 'leaf'.

#### maxClusterSize?

`number`

Largest cluster 'eom' may select (null: no limit).

#### metric?

`string`

'euclidean', 'manhattan' or 'chebyshev'.

#### minClusterSize?

`number`

Smallest group counted as a cluster.

#### minSamples?

`number`

Neighbours (the point included) defining the
  core distance; null means `minClusterSize`.

## Returns

`any`

`{ labels, probabilities, nClusters, nNoise, coreDistances, singleLinkageTree,
  condensedTree, stabilities, selectedClusters }`.
