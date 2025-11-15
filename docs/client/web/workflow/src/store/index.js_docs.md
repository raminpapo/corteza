# index.js

## File Metadata
- **Path**: `client/web/workflow/src/store/index.js`
- **Size**: 296 bytes
- **Language**: javascript
- **Lines**: 17

## Source Code

```javascript
import Vue from 'vue'
import Vuex from 'vuex'

import { store as cvStore } from '@cortezaproject/corteza-vue'

Vue.use(Vuex)

const store = new Vuex.Store({
  modules: {
    rbac: {
      namespaced: true,
      ...cvStore.RBAC(Vue.prototype.$AutomationAPI),
    },
  },
})

export default store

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

