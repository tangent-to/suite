---
title: "transform"
---

> **transform**(`model`, `Y`, `X?`): `any`[]

Defined in: [mva/rda.js:466](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/rda.js#L466)

Transform new data using fitted RDA model

## Parameters

### model

`any`

Fitted RDA model

### Y

`any`

New response data, or a table `{ data, response, predictors }` as
  `fit` takes (rows missing a value dropped unless `naOmit: false`)

### X?

`number`[][]

New explanatory data, with a response matrix

## Returns

`any`[]

Canonical scores
