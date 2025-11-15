# index.js

## File Metadata
- **Path**: `client/web/admin/src/store/ui/index.js`
- **Size**: 245 bytes
- **Language**: javascript
- **Lines**: 19

## Source Code

```javascript
import actions from './actions'
import mutations from './mutations'

export default {
  namespaced: true,

  state: {
    loader: 0,
  },

  getters: {
    isLoading (state) {
      return state.loader > 0
    },
  },

  actions,
  mutations,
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

