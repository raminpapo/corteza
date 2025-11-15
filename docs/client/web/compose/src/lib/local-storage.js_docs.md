# local-storage.js

## File Metadata
- **Path**: `client/web/compose/src/lib/local-storage.js`
- **Size**: 306 bytes
- **Language**: javascript
- **Lines**: 11

## Source Code

```javascript
export function getItem (key = '') {
  return JSON.parse(window.localStorage.getItem(key) || '[]')
}

export function setItem (key = '', value = []) {
  return window.localStorage.setItem(key, JSON.stringify(value))
}

export function removeItem (key = '') {
  return window.localStorage.removeItem(key)
}

```



## Overview

This is a javascript file.

This file contains 11 lines of javascript code.

## Detailed Analysis

**Exports**: getItem, setItem, removeItem

**Functions**: getItem, setItem, removeItem

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

