# users.js

## File Metadata
- **Path**: `client/web/compose/src/mixins/users.js`
- **Size**: 611 bytes
- **Language**: javascript
- **Lines**: 25

## Source Code

```javascript
export default {
  methods: {
    fetchUsers (fields = [], records = []) {
      if (records.length === 0 || fields.length === 0) {
        return
      }

      const list = [...new Set(records.map(r => {
        return fields
          .filter(c => c.kind === 'User')
          .map(f => {
            if (f.isSystem) {
              return [r[f.name]]
            } else {
              return f.isMulti ? r.values[f.name] : [r.values[f.name]]
            }
          })
      }).flat(Infinity))]

      if (list.length) {
        return this.$store.dispatch('user/resolveUsers', list)
      }
    },
  },
}

```



## Overview

This is a javascript file.

This file contains 25 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

