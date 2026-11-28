---
title: "Var"
---

Defined in: [tape.js:18](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/tape.js#L18)

A node in the computation graph.

## Constructors

### Constructor

> **new Var**(`value`, `parents?`, `backward?`, `recompute?`, `spec?`): `Var`

Defined in: [tape.js:35](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/tape.js#L35)

#### Parameters

##### value

`Tensor`

forward value

##### parents?

`Var`[] = `[]`

inputs this node was computed from

##### backward?

(`g`) => (`Float64Array`\<`ArrayBufferLike`\> \| ((`into`) => `void`))[]

given the gradient of the root w.r.t. this node's value, return the
  contribution to each parent, in `parents` order. `null` skips a parent
  (e.g. an integer index argument), which is cheaper than allocating a
  zero buffer. A function is an accumulator: it adds its contribution into
  the parent's gradient itself, for an op that touches only a small part
  of a large parent — one time step sliced from a whole sequence batch —
  and should not pay for a dense buffer the size of that parent.

##### recompute?

() => `void`

recompute this node's forward
  value IN PLACE from its parents' current values. Present on every op,
  absent on leaves. `compile()` replays a graph through these; see the
  in-place invariant documented on node.

##### spec?

`any` = `null`

#### Returns

`Var`

## Properties

### \_backward

> **\_backward**: (`g`) => (`Float64Array`\<`ArrayBufferLike`\> \| ((`into`) => `void`))[]

Defined in: [tape.js:38](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/tape.js#L38)

#### Parameters

##### g

`Float64Array`

#### Returns

(`Float64Array`\<`ArrayBufferLike`\> \| ((`into`) => `void`))[]

***

### \_recompute

> **\_recompute**: () => `void`

Defined in: [tape.js:39](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/tape.js#L39)

#### Returns

`void`

***

### grad

> **grad**: `Float64Array`\<`ArrayBufferLike`\>

Defined in: [tape.js:48](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/tape.js#L48)

***

### parents

> **parents**: `Var`[]

Defined in: [tape.js:37](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/tape.js#L37)

***

### spec

> **spec**: `object`

Defined in: [tape.js:46](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/tape.js#L46)

How to rebuild this node from its parents: the op's exported name and
its static (non-Var) arguments. What lets a compiled plan be written
out as data and rebuilt elsewhere. Null on a leaf.

#### args?

> `optional` **args?**: `any`[]

#### list?

> `optional` **list?**: `boolean`

#### op

> **op**: `string`

***

### value

> **value**: `Tensor`

Defined in: [tape.js:36](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/tape.js#L36)

## Accessors

### data

#### Get Signature

> **get** **data**(): `Float64Array`\<`ArrayBufferLike`\>

Defined in: [tape.js:55](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/tape.js#L55)

##### Returns

`Float64Array`\<`ArrayBufferLike`\>

***

### isScalar

#### Get Signature

> **get** **isScalar**(): `boolean`

Defined in: [tape.js:60](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/tape.js#L60)

True for a rank-0 node, the only kind `backward()` can seed on its own.

##### Returns

`boolean`

***

### shape

#### Get Signature

> **get** **shape**(): `number`[]

Defined in: [tape.js:51](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/tape.js#L51)

##### Returns

`number`[]

## Methods

### backward()

> **backward**(`seed?`): `Var`

Defined in: [tape.js:71](https://github.com/tangent-to/grad/blob/4956767689fc201e722bbf46ba81adcd2ddfe1ff/src/tape.js#L71)

Accumulate gradients through the graph, from this node backwards.

#### Parameters

##### seed?

`Float64Array`\<`ArrayBufferLike`\> \| `number`[]

gradient of the objective w.r.t.
  this node. Required unless the node is a scalar, where it defaults to 1.

#### Returns

`Var`
