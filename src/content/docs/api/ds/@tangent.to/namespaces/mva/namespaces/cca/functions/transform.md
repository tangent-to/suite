---
title: "transform"
---

> **transform**(`model`, `X`, `Y?`, `options?`): `any`

Defined in: [mva/cca.js:262](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/cca.js#L262)

Project new X and Y data onto their fitted canonical variates

## Parameters

### model

`any`

Fitted CCA model

### X

`any`

New X data matrix (n × p), or `{ data, X }`; or a table
  `{ data, X, Y }` for both sets, as `fit` takes (then no `Y`)

### Y?

`any`

New Y data matrix (n × q), or `{ data, Y }`

### options?

`any` = `{}`

Transform options

## Returns

`any`

Object with xScores and yScores arrays of score objects
