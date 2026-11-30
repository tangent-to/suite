---
title: "transform"
---

> **transform**(`model`, `X`): `any`[]

Defined in: [mva/lda.js:408](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/lda.js#L408)

Project new data onto the fitted discriminant axes

## Parameters

### model

`any`

Fitted LDA model

### X

`any`

New data matrix (n × p), or a table `{ X: columns, data }` (columns
  default to the fitted ones)

## Returns

`any`[]

Discriminant score objects, one per row
