---
title: "CompositionalOutlierDetector"
---

Defined in: [mva/composition.js:648](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L648)

Detect compositional outliers via the Mahalanobis distance in log-ratio
space, tested as a chi-squared variable (Filzmoser & Hron; Parent & Dafir,
1992).

`fit(reference)` estimates the centroid and (pseudo-inverse) covariance of
CLR or ILR coordinates, e.g. on a high-yielding subpopulation; `test(mat)`
returns `{ distances, pValues, outliers, df }` (squared distances,
chi-squared with D - 1 df). `compositionalOutliers` does both in one call.

## Constructors

### Constructor

> **new CompositionalOutlierDetector**(`opts?`): `CompositionalOutlierDetector`

Defined in: [mva/composition.js:654](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L654)

#### Parameters

##### opts?

###### alpha?

`number` = `0.05`

Significance level for the outlier flag.

###### transform?

`"clr"` \| `"ilr"` = `"clr"`

Log-ratio coordinates to use.

#### Returns

`CompositionalOutlierDetector`

## Properties

### alpha

> **alpha**: `number`

Defined in: [mva/composition.js:656](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L656)

***

### center

> **center**: `any`[]

Defined in: [mva/composition.js:678](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L678)

***

### covInverse

> **covInverse**: `any`

Defined in: [mva/composition.js:689](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L689)

***

### df

> **df**: `any`

Defined in: [mva/composition.js:673](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L673)

***

### dim

> **dim**: `any`

Defined in: [mva/composition.js:672](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L672)

***

### fitted

> **fitted**: `boolean`

Defined in: [mva/composition.js:657](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L657)

***

### nParts

> **nParts**: `any`

Defined in: [mva/composition.js:671](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L671)

***

### transform

> **transform**: `"clr"` \| `"ilr"`

Defined in: [mva/composition.js:655](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L655)

## Methods

### distance()

> **distance**(`mat`): `number`[]

Defined in: [mva/composition.js:695](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L695)

Squared Mahalanobis distance in log-ratio space for each row of `mat`.

#### Parameters

##### mat

`any`

#### Returns

`number`[]

***

### fit()

> **fit**(`mat`): `CompositionalOutlierDetector`

Defined in: [mva/composition.js:666](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L666)

Estimate the centroid and (pseudo-inverse) covariance in log-ratio space
from a reference composition - e.g. a healthy / high-yielding subpopulation.

#### Parameters

##### mat

`number`[][]

Strictly-positive reference composition.

#### Returns

`CompositionalOutlierDetector`

this

***

### pValue()

> **pValue**(`mat`): `number`[]

Defined in: [mva/composition.js:717](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L717)

Chi-squared p-value (upper tail, as R's `pchisq(D2, df, lower.tail =
FALSE)`) for each row's squared Mahalanobis distance.

#### Parameters

##### mat

`number`[][]

Composition(s) to test

#### Returns

`number`[]

One p-value per row

***

### test()

> **test**(`mat`): `object`

Defined in: [mva/composition.js:727](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/mva/composition.js#L727)

Test rows for compositional outlyingness against the fitted reference.

#### Parameters

##### mat

`number`[][]

Composition(s) to test (e.g. all
  experimental samples, or external standards to project).

#### Returns

`object`

##### df

> **df**: `number`

##### distances

> **distances**: `number`[]

##### outliers

> **outliers**: `boolean`[]

##### pValues

> **pValues**: `number`[]
