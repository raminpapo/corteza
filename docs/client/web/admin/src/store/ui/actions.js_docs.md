# actions.js

## File Metadata
- **Path**: `client/web/admin/src/store/ui/actions.js`
- **Size**: 258 bytes
- **Language**: javascript
- **Lines**: 19

## Source Code

```javascript
import {
  LOADER_INC,
  LOADER_DEC,
  LOADER_HIDE,
} from './types'

export default {
  incLoader ({ commit }) {
    commit(LOADER_INC)
  },

  decLoader ({ commit }) {
    commit(LOADER_DEC)
  },

  hideLoader ({ commit }) {
    commit(LOADER_HIDE)
  },
}

```



## Overview

This is a javascript file.

This file contains 19 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

