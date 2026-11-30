---
title: "transform"
---

> **transform**(`model`, `X`): `any`[]

Defined in: [mva/pca.js:257](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/pca.js#L257)

Transform new data using fitted PCA model

## Parameters

### model

`any`

Fitted PCA model

### X

`any`

New data: a matrix, row objects, or a table
  `{ data, columns }` (`X` an alias of `columns`; columns default to the fitted ones; rows missing a value
  dropped unless `naOmit: false`)

## Returns

`any`[]

Transformed scores
