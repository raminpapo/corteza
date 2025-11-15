# routes.js

## File Metadata
- **Path**: `client/web/discovery/src/views/routes.js`
- **Size**: 195 bytes
- **Language**: javascript
- **Lines**: 10

## Source Code

```javascript
export default [
  {
    name: 'root',
    path: '',
    component: () => import('./Layout.vue'),
  },

  // When everything else fails, go to root
  { path: '*', redirect: { name: 'root' } },
]

```



## Overview

This is a javascript file.

This file contains 10 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

