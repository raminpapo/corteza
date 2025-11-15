# index.js

## File Metadata
- **Path**: `client/web/admin/src/store/index.js`
- **Size**: 631 bytes
- **Language**: javascript
- **Lines**: 31

## Source Code

```javascript
import Vue from 'vue'
import Vuex from 'vuex'

import ui from './ui'
import { store as cvStore } from '@cortezaproject/corteza-vue'

Vue.use(Vuex)

export default new Vuex.Store({
  strict: process.env.NODE_ENV !== 'production',

  modules: {
    ui,
    rbac: {
      namespaced: true,
      ...cvStore.RBAC(
        Vue.prototype.$SystemAPI,
        Vue.prototype.$ComposeAPI,
        Vue.prototype.$AutomationAPI,
      ),
    },
    wfPrompts: {
      namespaced: true,
      ...cvStore.wfPrompts({
        api: Vue.prototype.$AutomationAPI,
        ws: Vue.prototype.$socket,
        webapp: 'admin',
      }),
    },
  },
})

```



## Overview

This is a javascript file.

This file contains 31 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

