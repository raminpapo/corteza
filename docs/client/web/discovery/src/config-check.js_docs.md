# config-check.js

## File Metadata
- **Path**: `client/web/discovery/src/config-check.js`
- **Size**: 232 bytes
- **Language**: javascript
- **Lines**: 8

## Source Code

```javascript
[
  'CortezaAPI',
].forEach((cfg) => {
  if (window[cfg] === undefined) {
    throw new Error(`Missing or invalid configuration. 
          Make sure there is a public/config.js configuration file with window.${cfg} entry.`)
  }
})

```



## Overview

This is a javascript file.

This file contains 8 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

