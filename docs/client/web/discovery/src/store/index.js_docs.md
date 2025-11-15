# index.js

## File Metadata
- **Path**: `client/web/discovery/src/store/index.js`
- **Size**: 641 bytes
- **Language**: javascript
- **Lines**: 36

## Source Code

```javascript
import Vue from 'vue'
import Vuex from 'vuex'

Vue.use(Vuex)

export default new Vuex.Store({
  state: {
    processing: false,
    types: [],
    aggregations: [],
    modules: [],
    namespaces: [],
  },
  mutations: {
    updateProcessing (state, value = false) {
      state.processing = value
    },

    updateTypes (state, types) {
      state.types = types
    },
    updateAggregations (state, aggs) {
      state.aggregations = aggs
    },
    updateModules (state, value) {
      state.modules = value
    },
    updateNamespaces (state, value) {
      state.namespaces = value
    },
  },
  actions: {
  },
  modules: {
  },
})

```



## Overview

This is a javascript file.

This file contains 36 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

