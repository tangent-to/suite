---
title: "plotHCA"
---

> **plotHCA**(`result`): `any`

Defined in: [plot/plotHCA.js:14](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/plotHCA.js#L14)

Dendrogram specification of a hierarchical clustering; render it with
`.show(createD3DendrogramRenderer(d3))`.

## Parameters

### result

`any`

`ml.HCA`'s `.model`, or `ml.hca.fit()`'s result

## Returns

`any`

`{ type: 'dendrogram', data: { nodes, merges }, config }` with a `show(renderer)` method
