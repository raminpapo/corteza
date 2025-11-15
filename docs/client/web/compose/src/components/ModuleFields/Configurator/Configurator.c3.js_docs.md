# Configurator.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/ModuleFields/Configurator/Configurator.c3.js`
- **Size**: 460 bytes
- **Language**: javascript
- **Lines**: 22

## Source Code

```javascript
// eslint-disable-next-line
import { compose } from '@cortezaproject/corteza-js'
import * as fieldTypes from './loader'

const props = {
  namespace: new compose.Namespace(),
  module: new compose.Module(),
  field: new compose.ModuleFieldBool({
    options: {
      trueLabel: 'true',
      falseLabel: 'false',
    },
  }),
}

export default {
  name: { ...fieldTypes },
  group: ['ModuleFields', 'Configurator'],
  ...fieldTypes,
  props,
  controls: [],
}

```



## Overview

eslint-disable-next-line

This file contains 22 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

