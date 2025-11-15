# main.js

## File Metadata
- **Path**: `client/web/discovery/src/main.js`
- **Size**: 504 bytes
- **Language**: javascript
- **Lines**: 26

## Source Code

```javascript
import Vue from 'vue'
import App from './App.vue'
import router from './router'
import store from './store'
import { i18n } from '@cortezaproject/corteza-vue'

import './themes'
import './config-check'
import './console-splash'
import './plugins'
import './mixins'
import './components'

new Vue({
  router,
  store,
  i18n: i18n(Vue,
    { app: 'corteza-webapp-discovery' },
    'general',
    'notification',
    'navigation',
    'filters',
    'search',
  ),
  render: h => h(App),
}).$mount('#app')

```



## Overview

This is a javascript file.

This file contains 26 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

