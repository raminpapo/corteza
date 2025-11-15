# index.js

## File Metadata
- **Path**: `client/web/compose/src/store/index.js`
- **Size**: 1,261 bytes
- **Language**: javascript
- **Lines**: 46

## Source Code

```javascript
import Vue from 'vue'
import Vuex from 'vuex'

import namespace from './namespace'
import module from './module'
import page from './page'
import pageLayout from './page-layout'
import chart from './chart'
import record from './record'
import user from './user'
import languages from './languages'
import ui from './ui'
import { store as cvStore } from '@cortezaproject/corteza-vue'

Vue.use(Vuex)

export default new Vuex.Store({
  strict: process.env.NODE_ENV !== 'production',

  modules: {
    namespace: namespace(Vue.prototype.$ComposeAPI),
    module: module(Vue.prototype.$ComposeAPI),
    page: page(Vue.prototype.$ComposeAPI),
    pageLayout: pageLayout(Vue.prototype.$ComposeAPI),
    chart: chart(Vue.prototype.$ComposeAPI),
    record: record(Vue.prototype.$ComposeAPI),
    user: user(Vue.prototype.$SystemAPI),
    languages: languages(Vue.prototype.$SystemAPI),
    ui: ui(Vue.prototype.$ComposeAPI),
    rbac: {
      namespaced: true,
      ...cvStore.RBAC(
        Vue.prototype.$ComposeAPI,
        Vue.prototype.$SystemAPI,
      ),
    },
    wfPrompts: {
      namespaced: true,
      ...cvStore.wfPrompts({
        api: Vue.prototype.$AutomationAPI,
        ws: Vue.prototype.$socket,
        webapp: 'compose',
      }),
    },
  },
})

```



## Overview

This is a javascript file.

This file contains 46 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

