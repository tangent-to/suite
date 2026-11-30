---
title: "luFactorSolve"
---

> **luFactorSolve**(`fac`, `b`): `Float64Array`\<`ArrayBufferLike`\>

Defined in: [lu.js:147](https://github.com/tangent-to/lina/blob/c15858b3a1898561513d669552f0e8c4b80cdd35/src/lu.js#L147)

Solve A x = b from a packed factorization returned by luFactor().

## Parameters

### fac

luFactor() result

#### lu

`Float64Array`

#### n

`number`

#### perm

`Int32Array`

### b

`number`[] \| `Float64Array`\<`ArrayBufferLike`\>

Right-hand side (length n, not modified)

## Returns

`Float64Array`\<`ArrayBufferLike`\>

Solution vector x
