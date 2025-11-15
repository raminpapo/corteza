# routes.js

## File Metadata
- **Path**: `client/web/reporter/src/views/routes.js`
- **Size**: 682 bytes
- **Language**: javascript
- **Lines**: 17

## Source Code

```javascript
export default [
  {
    path: '',
    name: 'root',
    redirect: { name: 'report.list' },
    component: () => import('./Layout'),
    children: [
      { name: 'report.list', path: 'list', component: () => import('./Report/List') },
      { name: 'report.create', path: 'new', component: () => import('./Report/Edit') },
      { name: 'report.view', path: '/:reportID', component: () => import('./Report/View') },
      { name: 'report.edit', path: '/:reportID/edit', component: () => import('./Report/Edit') },
      { name: 'report.builder', path: '/:reportID/builder', component: () => import('./Report/Builder') },
    ],
  },

  { path: '*', redirect: { name: 'root' } },
]

```



## Overview

This is a javascript file.

This file contains 17 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

