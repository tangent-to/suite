---
title: "guardProbability"
---

> **guardProbability**(`value`, `name?`): `number`

Defined in: [core/math.js:56](https://github.com/tangent-to/ds/blob/07fcd23a272e3f9af1f705b8ebe7010092ae1c5c/src/core/math.js#L56)

Guard against values outside [0, 1]

## Parameters

### value

`number`

Value to check

### name?

`string` = `'value'`

Name for error message

## Returns

`number`

The value if valid

## Throws

If value is outside [0, 1]
