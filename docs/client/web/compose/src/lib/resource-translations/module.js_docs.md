# module.js

## File Metadata
- **Path**: `client/web/compose/src/lib/resource-translations/module.js`
- **Size**: 594 bytes
- **Language**: javascript
- **Lines**: 18

## Source Code

```javascript
import { getter } from './util'
import moduleFieldResTr from './module-field'
import moduleFieldSelectResTr from './module-field-select'

export default function (mod, translations, currentLanguage, resource) {
  const get = getter(translations, currentLanguage, resource)

  mod.name = get('name')

  for (const f of mod.fields) {
    const fRes = `compose:module-field/${mod.namespaceID}/${mod.moduleID}/${f.fieldID}`
    moduleFieldResTr(f, translations, currentLanguage, fRes)

    if (f.kind === 'Select') {
      moduleFieldSelectResTr(f, translations, currentLanguage, fRes)
    }
  }
}

```



## Overview

This is a javascript file.

This file contains 18 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

