# module-field.js

## File Metadata
- **Path**: `client/web/compose/src/lib/resource-translations/module-field.js`
- **Size**: 692 bytes
- **Language**: javascript
- **Lines**: 17

## Source Code

```javascript
import { getter } from './util'

export default function (field, translations, currentLanguage, resource) {
  const get = getter(translations, currentLanguage, resource)

  field.label = get('label')
  field.options.description.view = get('meta.description.view') || undefined
  field.options.description.edit = get('meta.description.edit') || undefined
  field.options.hint.view = get('meta.hint.view') || undefined
  field.options.hint.edit = get('meta.hint.edit') || undefined

  if (field.expressions && Array.isArray(field.expressions.validators)) {
    for (const vld of field.expressions.validators) {
      vld.error = get(`expression.validator.${vld.validatorID}.error`)
    }
  }
}

```



## Overview

This is a javascript file.

This file contains 17 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

