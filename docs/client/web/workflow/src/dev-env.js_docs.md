# dev-env.js

## File Metadata
- **Path**: `client/web/workflow/src/dev-env.js`
- **Size**: 825 bytes
- **Language**: javascript
- **Lines**: 42

## Source Code

```javascript
import Vue from 'vue'
import Router from 'vue-router'
import BootstrapVue from 'bootstrap-vue'
import c3catalogue from './components/C3'
import { components, i18n } from '@cortezaproject/corteza-vue'
import './components'
import './themes'

const routes = [
  {
    path: '/c3',
    name: 'c3',
    component: components.C3.View,
    props: { catalogue: c3catalogue },
  },
  { path: '*', redirect: { name: 'c3' } },
]

Vue.use(Router)
Vue.use(BootstrapVue)

export default new Vue({
  el: '#app',
  name: 'DevEnv',
  template: '<router-view/>',
  router: new Router({
    mode: 'history',
    routes,
  }),
  i18n: i18n(Vue,
    { app: 'corteza-webapp-workflow' },
    'configurator',
    'editor',
    'help',
    'general',
    'navigation',
    'notification',
    'permissions',
    'configurator',
    'steps',
  ),
})

```



## Overview

This is a javascript file.

This file contains 42 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

