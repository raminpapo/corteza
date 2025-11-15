# routes.js

## File Metadata
- **Path**: `client/web/workflow/src/views/routes.js`
- **Size**: 518 bytes
- **Language**: javascript
- **Lines**: 15

## Source Code

```javascript
export default [
  {
    path: '',
    name: 'root',
    redirect: { name: 'workflow.list' },
    component: () => import('./Layout.vue'),
    children: [
      { name: 'workflow.list', path: '/list', component: () => import('./Workflow/List.vue') },
      { name: 'workflow.create', path: 'new', component: () => import('./Workflow/Editor.vue') },
      { name: 'workflow.edit', path: ':workflowID/edit', component: () => import('./Workflow/Editor.vue') },
    ],
  },

  { path: '*', redirect: { name: 'root' } },
]

```



## Overview

This is a javascript file.

This file contains 15 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

