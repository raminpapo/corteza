# languages.js

## File Metadata
- **Path**: `client/web/compose/src/store/languages.js`
- **Size**: 905 bytes
- **Language**: javascript
- **Lines**: 47

## Source Code

```javascript
const types = {
  pending: 'pending',
  completed: 'completed',
  updateSet: 'updateSet',
}

export default function (SystemAPI) {
  return {
    namespaced: true,

    state: {
      pending: false,
      set: [],
    },

    getters: {
      pending: (state) => state.pending,
      default: (state) => state.set.length > 0 ? state.set[0] : undefined,
      set: (state) => state.set,
    },

    actions: {
      async load ({ commit }) {
        commit(types.pending)
        return SystemAPI.localeList().then(({ set }) => {
          commit(types.updateSet, set)
        }).finally(() => {
          commit(types.completed)
        })
      },
    },

    mutations: {
      [types.pending] (state) {
        state.pending = true
      },

      [types.completed] (state) {
        state.pending = false
      },

      [types.updateSet] (state, set) {
        state.set = set
      },
    },
  }
}

```



## Overview

This is a javascript file.

This file contains 47 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

