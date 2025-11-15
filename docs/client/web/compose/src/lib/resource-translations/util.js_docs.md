# util.js

## File Metadata
- **Path**: `client/web/compose/src/lib/resource-translations/util.js`
- **Size**: 393 bytes
- **Language**: javascript
- **Lines**: 11

## Source Code

```javascript
export function finder (translations, currentLanguage, resource) {
  return (key) => {
    return translations.find(t => t.key === key && t.lang === currentLanguage && t.resource === resource)
  }
}

export function getter (translations, currentLanguage, resource) {
  return (key) => {
    return (finder(translations, currentLanguage, resource)(key) || { message: undefined }).message
  }
}

```



## Overview

This is a javascript file.

This file contains 11 lines of javascript code.

## Detailed Analysis

**Exports**: finder, getter

**Functions**: finder, getter

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

