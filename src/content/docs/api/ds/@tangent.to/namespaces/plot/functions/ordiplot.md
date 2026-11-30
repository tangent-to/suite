---
title: "ordiplot"
---

> **ordiplot**(`result`, `options?`): `any`

Defined in: [plot/ordiplot.js:45](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/plot/ordiplot.js#L45)

Biplot of a fitted PCA, LDA or RDA (the estimator or its `.model`): scores as
points, loadings (and RDA predictors) as arrows. Returns a plot
specification; `.show(Plot)` renders it with Observable Plot.

## Parameters

### result

`any`

Fitted `mva.PCA`, `mva.LDA` or `mva.RDA`, or its `.model`

### options?

#### axis1?

`number` = `1`

Horizontal axis

#### axis2?

`number` = `2`

Vertical axis

#### color?

`any` = `null`

Merged into Plot's `color` scale, e.g. `{ scheme: 'Observable10' }`

#### colorBy?

`any` = `null`

Group per point: an array, an iterable
  (an Arquero column), `{ data, column }`, or a column name of the table the model was fitted on

#### height?

`number` = `400`

#### labelNudge?

`number` = `1`

Distance of arrow labels past the tips

#### labelRepel?

`boolean` = `true`

Move arrow labels apart so they do not overlap

#### labels?

`any` = `null`

Point labels, in the same forms as `colorBy`

#### loadingColor?

`string` = `null`

Arrow stroke; 'red' ('blue' for RDA responses)

#### loadingFactor?

`number` = `0`

Arrow multiplier; 0 fits the longest arrow to 90% of the score cloud

#### loadingScale?

`number` = `3`

Constant on the arrows; only matters with an explicit `loadingFactor`

#### loadingTextColor?

`string` = `null`

Arrow label fill; 'darkred' ('darkblue' for RDA)

#### minLoadingContribution?

`number` = `0`

Hide arrows whose share of the summed squared length on
  the two axes is below this fraction (e.g. 0.02); the others keep their length

#### minPredictorContribution?

`number` = `null`

The same for RDA predictor arrows; null follows
  `minLoadingContribution`

#### pointColor?

`string` = `'steelblue'`

Point fill without `colorBy`

#### pointRadius?

`number` = `4`

#### predictorColor?

`string` = `null`

RDA predictor arrow stroke; 'red'

#### predictorFactor?

`number` = `null`

RDA predictor arrows; null follows `loadingFactor`

#### predictorTextColor?

`string` = `null`

RDA predictor label fill; follows `predictorColor`,
  else 'darkred'

#### showCentroids?

`boolean` = `false`

Draw class centroids (LDA)

#### showConvexHulls?

`boolean` = `false`

Draw a hull around each group

#### showLoadings?

`boolean` = `true`

Draw loading arrows (PCA, RDA)

#### symbolBy?

`boolean` = `false`

Also encode groups by symbol

#### type?

`"pca"` \| `"lda"` \| `"rda"` = `null`

Detected from the result when null

#### width?

`number` = `640`

## Returns

`any`

Plot specification (`{ type, data, axes, marks, ... }`) with a `show(Plot, overrides?)` method

## Example

```ts
plot.ordiplot(pca, { colorBy: 'species' }).show(Plot); // species: a column of the fitted table
```
