# files.js

## File Metadata
- **Path**: `lib/vue/src/mixins/files.js`
- **Size**: 684 bytes
- **Language**: javascript
- **Lines**: 22

## Source Code

```javascript
import mime from 'mime-types'

export default {
  methods: {
    /**
     * Checks if given file
     * @param {String} fileName File in question
     * @param {Array<String>} accepted Array of accepted mime types
     * @returns {Boolean} If this file is acceptable
     */
    // eslint-disable-next-line @typescript-eslint/explicit-function-return-type
    validateFileType (fileName = '', accepted = ['*/*']) {
      const t = mime.lookup(fileName)
      return !!accepted.find(at => {
        at = at.split('/')
        at[0] = at[0] === '*' ? '.*?' : at[0]
        at[1] = at[1] === '*' ? '.*?' : at[1]
        return (new RegExp(at.join('\\/'))).exec(t)
      })
    },
  },
}

```



## Overview

This is a javascript file.

This file contains 22 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

