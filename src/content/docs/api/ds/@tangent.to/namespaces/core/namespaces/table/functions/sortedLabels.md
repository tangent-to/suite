---
title: "sortedLabels"
---

> **sortedLabels**(`values?`): `any`[]

Defined in: [core/table.js:235](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/core/table.js#L235)

Distinct labels in sorted order, as scikit-learn's `classes_` and the factor
levels of ds's formulas: numbers by value, booleans false then true, strings
(and mixed labels, by their text) in code-point order. Missing values
(null, undefined, NaN) are left out.

## Parameters

### values?

`any`[] = `[]`

## Returns

`any`[]

The distinct labels, sorted
