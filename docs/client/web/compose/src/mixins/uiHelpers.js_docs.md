# uiHelpers.js

## File Metadata
- **Path**: `client/web/compose/src/mixins/uiHelpers.js`
- **Size**: 552 bytes
- **Language**: javascript
- **Lines**: 24

## Source Code

```javascript
export default {
  methods: {
    getBreakpoint () {
      let breakpoint
      const width = window.innerWidth

      if (width < 576) {
        breakpoint = 'xs'
      } else if (width >= 576 && width < 768) {
        breakpoint = 'sm'
      } else if (width >= 768 && width < 992) {
        breakpoint = 'md'
      } else if (width >= 992 && width < 1200) {
        breakpoint = 'lg'
      } else if (width >= 1200 && width < 1400) {
        breakpoint = 'xl'
      } else {
        breakpoint = 'xxl'
      }

      return breakpoint
    },
  },
}

```



## Overview

This is a javascript file.

This file contains 24 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

