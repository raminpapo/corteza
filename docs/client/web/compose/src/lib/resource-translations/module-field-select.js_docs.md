# module-field-select.js

## File Metadata
- **Path**: `client/web/compose/src/lib/resource-translations/module-field-select.js`
- **Size**: 613 bytes
- **Language**: javascript
- **Lines**: 21

## Source Code

```javascript
import { getter } from './util'

// @note copied from FieldSelectTranslator.vue
const keyPrefix = 'meta.options.'
const keySuffix = '.text'

export default function (field, translations, currentLanguage, resource) {
  const get = getter(translations, currentLanguage, resource)

  field.options.options = field.options.options.map(opt => {
    if (typeof opt === 'string') {
      return { value: opt, text: get(`${keyPrefix}${opt}${keySuffix}`) || opt }
    }

    if (typeof opt === 'object' && opt.value) {
      opt.text = get(`${keyPrefix}${opt.value}${keySuffix}`) || opt.value
    }

    return opt
  })
}

```



## Overview

@note copied from FieldSelectTranslator.vue

This file contains 21 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

