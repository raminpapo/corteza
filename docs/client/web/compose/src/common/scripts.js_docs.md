# scripts.js

## File Metadata
- **Path**: `client/web/compose/src/common/scripts.js`
- **Size**: 411 bytes
- **Language**: javascript
- **Lines**: 14

## Source Code

```javascript
export const rgbaRegex = /^rgba\((\d+),.*?(\d+),.*?(\d+),.*?(\d*\.?\d*)\)$/

const ln = (n) => Math.round(n < 0 ? 255 + n : (n > 255) ? n - 255 : n)
export const toRGBA = ([r, g, b, a]) =>
  `rgba(${ln(r)}, ${ln(g)}, ${ln(b)}, ${a})`

export const removeDup = (set, key) => {
  const exists = new Set()
  return set.filter(s => {
    const isN = !exists.has(s[key])
    exists.add(s[key])
    return isN
  })
}

```



## Overview

This is a javascript file.

This file contains 14 lines of javascript code.

## Detailed Analysis

**Exports**: rgbaRegex, toRGBA, removeDup

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

