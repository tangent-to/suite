---
title: "plotScree"
---

> **plotScree**(`result`, `options?`): `any`

Defined in: [plot/plotScree.js:14](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/plotScree.js#L14)

Scree plot: percent of variance explained per component, as a plot
specification; `.show(Plot)` renders it with Observable Plot.

## Parameters

### result

A fitted model's `.model`, e.g. `pca.model`

#### varianceExplained

`number`[]

### options?

#### cumulative?

`boolean` = `false`

Also draw the cumulative percentage

#### height?

`number` = `300`

#### width?

`number` = `640`

## Returns

`any`

Plot specification with a `show(Plot)` method
