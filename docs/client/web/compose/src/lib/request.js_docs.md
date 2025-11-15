# request.js

## File Metadata
- **Path**: `client/web/compose/src/lib/request.js`
- **Size**: 387 bytes
- **Language**: javascript
- **Lines**: 13

## Source Code

```javascript
/**
 * Decodes special flag to help the backend understand language of the payload sent
 *
 * @param resourceTranslationLanguage
 * @returns {{headers: {'Content-Language'}}|{}}
 */
export function config ({ resourceTranslationLanguage }) {
  if (resourceTranslationLanguage === undefined) {
    return {}
  }

  return { headers: { 'Content-Language': resourceTranslationLanguage } }
}

```



## Overview



This file contains 13 lines of javascript code.

## Detailed Analysis

**Exports**: config

**Functions**: config

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

