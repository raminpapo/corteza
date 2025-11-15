# index.js

## File Metadata
- **Path**: `client/web/discovery/src/router/index.js`
- **Size**: 319 bytes
- **Language**: javascript
- **Lines**: 20

## Source Code

```javascript
import Vue from 'vue'
import VueRouter from 'vue-router'

Vue.use(VueRouter)

const routes = [
  {
    name: 'root',
    path: '/',
    component: () => import('../views/Layout'),
  },
  { path: '*', redirect: { name: 'root' } },
]

const router = new VueRouter({
  mode: 'history',
  routes,
})

export default router

```



## Overview

This is a javascript file.

This file contains 20 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

