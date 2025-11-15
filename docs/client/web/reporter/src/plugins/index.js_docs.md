# index.js

## File Metadata
- **Path**: `client/web/reporter/src/plugins/index.js`
- **Size**: 593 bytes
- **Language**: javascript
- **Lines**: 22

## Source Code

```javascript
import Vue from 'vue'
import Router from 'vue-router'
import { BootstrapVue, BootstrapVueIcons } from 'bootstrap-vue'

import { plugins } from '@cortezaproject/corteza-vue'

Vue.use(Router)

Vue.use(BootstrapVue, {
  BToast: {
    // see https://bootstrap-vue.org/docs/components/toast#comp-ref-b-toast-props
    autoHideDelay: 7000,
    toaster: 'b-toaster-bottom-right',
  },
})
Vue.use(BootstrapVueIcons)

Vue.use(plugins.Auth(), { app: 'reporter' })

Vue.use(plugins.CortezaAPI('system'))
Vue.use(plugins.CortezaAPI('compose'))
Vue.use(plugins.Settings, { api: Vue.prototype.$SystemAPI })

```



## Overview

This is a javascript file.

This file contains 22 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

