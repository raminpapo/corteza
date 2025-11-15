# navbar_collapse.js

## File Metadata
- **Path**: `client/web/compose/src/mixins/navbar_collapse.js`
- **Size**: 197 bytes
- **Language**: javascript
- **Lines**: 14

## Source Code

```javascript
export default {
  data () {
    return {
      visible: false,
    }
  },

  methods: {
    toggleNav (visible) {
      this.visible = visible
      this.$emit('toggleNav', visible)
    },
  },
}

```



## Overview

This is a javascript file.

This file contains 14 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

