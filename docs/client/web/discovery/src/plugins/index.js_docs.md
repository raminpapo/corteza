# index.js

## File Metadata
- **Path**: `client/web/discovery/src/plugins/index.js`
- **Size**: 335 bytes
- **Language**: javascript
- **Lines**: 10

## Source Code

```javascript
import Vue from 'vue'
import Router from 'vue-router'
import { plugins } from '@cortezaproject/corteza-vue'
import DiscoveryAPI from './searcher.js'

Vue.use(Router)
Vue.use(plugins.Auth(), { app: 'discovery' })
Vue.use(plugins.CortezaAPI('system'))
Vue.use(plugins.Settings, { api: Vue.prototype.$SystemAPI })
Vue.use(DiscoveryAPI())

```



## Overview

This is a javascript file.

This file contains 10 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

