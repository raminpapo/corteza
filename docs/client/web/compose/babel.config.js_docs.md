# babel.config.js

## File Metadata
- **Path**: `client/web/compose/babel.config.js`
- **Size**: 197 bytes
- **Language**: javascript
- **Lines**: 13

## Source Code

```javascript
module.exports = {
  presets: [
    ['@vue/app', { useBuiltIns: 'entry' }],
  ],

  env: {
    test: {
      plugins: [
        ['istanbul', { useInlineSourceMaps: false }],
      ],
    },
  },
}

```



## Overview

This is a javascript file.

This file contains 13 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

