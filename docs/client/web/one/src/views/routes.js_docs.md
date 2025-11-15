# routes.js

## File Metadata
- **Path**: `client/web/one/src/views/routes.js`
- **Size**: 578 bytes
- **Language**: javascript
- **Lines**: 31

## Source Code

```javascript
/**
 * Simple route generator
 *
 * @param name {String}
 * @param path {String}
 * @param component {String}
 * @returns {Object}
 */
function r (name, path, component) {
  return {
    path,
    name,
    component: () => import('./' + component + '.vue'),
    props: true,
    // canReuse: false,
  }
}

export default [
  r('layout', '/', 'Layout'),

  {
    ...r('bridge', '/bridge', 'Bridge/index'),
    children: [
      r('bridge-jitsi', 'jitsi', 'Bridge/Jitsi'),
    ],
  },

  // When everything else fails, go to root
  { path: '*', redirect: { name: 'layout' } },
]

```



## Overview



This file contains 31 lines of javascript code.

## Detailed Analysis

**Functions**: r

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

