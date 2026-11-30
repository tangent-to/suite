---
title: "default"
---

> **default**: `object`

Defined in: [index.js:26](https://github.com/tangent-to/ds/blob/bf8688c441e9345fda9f70f0a626163a1c18c856/src/index.js#L26)

Default export bundling every namespace (core, stats, ml, mva, plot) under
one object for convenient single-import usage.

## Type Declaration

### core

> **core**: [`core`](../@tangent.to/namespaces/core/README.md)

Core module exports

### help

> **help**: (`name?`) => `Promise`\<`string`\>

This package's documentation, for where the README is out of reach, such
as a notebook, and for coding assistants.

#### Parameters

##### name?

`string`

an export, such as `'stats.GLM'`, or its last part, `'GLM'`

#### Returns

`Promise`\<`string`\>

its declaration, options and examples; without
  `name`, the overview and a line per export

#### Example

```ts
await help();           // overview and index
await help('GLM');  // one export in full
```

### ml

> **ml**: [`ml`](../@tangent.to/namespaces/ml/README.md)

Machine Learning module exports

### mva

> **mva**: [`mva`](../@tangent.to/namespaces/mva/README.md)

Multivariate Analysis module exports

Provide both the functional namespaces (pca, hca, lda, rda) and the
class-based PCA and LDA estimators. Import the classes and re-export them
together with the functional namespaces to ensure consumers can import
either the functional API or the class-based estimators.

### plot

> **plot**: [`plot`](../@tangent.to/namespaces/plot/README.md)

Visualization module
Observable Plot configuration generators for data analysis

### stats

> **stats**: [`stats`](../@tangent.to/namespaces/stats/README.md)

Stats module exports

### version

> **version**: `string`

This package's version.
