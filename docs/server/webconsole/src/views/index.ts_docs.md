# index.ts

## File Metadata
- **Path**: `server/webconsole/src/views/index.ts`
- **Size**: 583 bytes
- **Language**: typescript
- **Lines**: 23

## Source Code

```typescript
import { createRouter, createWebHistory } from 'vue-router'
import HomeView from './HomeView.vue'

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    {
      path: '/',
      name: 'home',
      component: HomeView
    },
    {
      path: '/log-viewer',
      name: 'log-viewer',
      // route level code-splitting
      // this generates a separate chunk (About.[hash].js) for this route
      // which is lazy-loaded when the route is visited.
      component: () => import('./LogViewer.vue')
    }
  ]
})

export default router

```



## Overview

This is a typescript file.

This file contains 23 lines of typescript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

