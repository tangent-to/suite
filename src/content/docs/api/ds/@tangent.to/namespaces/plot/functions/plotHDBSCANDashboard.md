---
title: "plotHDBSCANDashboard"
---

> **plotHDBSCANDashboard**(`model`, `data?`, `options?`): `any`

Defined in: [plot/plotHDBSCAN.js:335](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/plotHDBSCAN.js#L335)

Membership, condensed tree and stability plots of one model together.

## Parameters

### model

`any`

Fitted HDBSCAN model.

### data?

`any`[] \| `number`[][]

Data the model was fitted on.

### options?

`any` = `{}`

Options passed to each plot.

## Returns

`any`

`{ type: 'hdbscanDashboard', plots: { membership, condensedTree, stability } }`.
