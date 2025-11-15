# mutations.js

## File Metadata
- **Path**: `client/web/admin/src/store/ui/mutations.js`
- **Size**: 277 bytes
- **Language**: javascript
- **Lines**: 21

## Source Code

```javascript
import {
  LOADER_INC,
  LOADER_DEC,
  LOADER_HIDE,
} from './types'

export default {
  [LOADER_INC] (state) {
    state.loader++
  },

  [LOADER_DEC] (state) {
    if (state.loader > 0) {
      state.loader--
    }
  },

  [LOADER_HIDE] (state) {
    state.loader = 0
  },
}

```



## Overview

This is a javascript file.

This file contains 21 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

