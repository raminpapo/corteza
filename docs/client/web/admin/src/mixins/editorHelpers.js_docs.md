# editorHelpers.js

## File Metadata
- **Path**: `client/web/admin/src/mixins/editorHelpers.js`
- **Size**: 437 bytes
- **Language**: javascript
- **Lines**: 21

## Source Code

```javascript
import { mapActions } from 'vuex'

export default {
  methods: {
    ...mapActions({
      incLoader: 'ui/incLoader',
      decLoader: 'ui/decLoader',
    }),

    /**
     * Animates a checkmark on a submit button when a request has successfully resolved
     * @param key {String}
     */
    animateSuccess (key) {
      this[key].success = true
      setTimeout(() => {
        this[key].success = false
      }, 2000)
    },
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

