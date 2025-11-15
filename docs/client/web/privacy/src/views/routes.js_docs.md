# routes.js

## File Metadata
- **Path**: `client/web/privacy/src/views/routes.js`
- **Size**: 1,018 bytes
- **Language**: javascript
- **Lines**: 19

## Source Code

```javascript
export default [
  {
    path: '',
    name: 'root',
    redirect: 'dashboard',
    component: () => import('./Layout'),
    children: [
      { name: 'dashboard', path: '/dashboard', component: () => import('./Privacy/Dashboard') },
      { name: 'sensitive-data', path: '/sensitive-data', component: () => import('./Privacy/SensitiveData') },
      { name: 'data-overview', path: '/data-overview', component: () => import('./Privacy/DataOverview/') },
      { name: 'data-overview.application', path: '/data-overview/application', component: () => import('./Privacy/DataOverview/Application') },
      { name: 'request.list', path: '/request/list', component: () => import('./Privacy/Request/List') },
      { name: 'request.view', path: '/request/:requestID?', component: () => import('./Privacy/Request/View'), props: true },
      { name: 'request.create', path: '/request/:kind/new', component: () => import('./Privacy/Request/Create'), props: true },
    ],
  },

  { path: '*', redirect: { name: 'root' } },
]

```



## Overview

This is a javascript file.

This file contains 19 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

