# applications.js

## File Metadata
- **Path**: `client/web/one/src/store/applications.js`
- **Size**: 1,318 bytes
- **Language**: javascript
- **Lines**: 60

## Source Code

```javascript
const state = {
  set: [],
}

const getters = {
  set (state) {
    return state.set
  },

  unifyOnly (state) {
    return state.set.filter(({ unify: { listed } = { listed: false } }) => listed)
  },
}

const mutations = {
  updateSet (state, set) {
    state.set = set
  },
}

/**
 * @param localStorage
 * @param api
 */
export default ({ api }) => {
  return {
    namespaced: true,

    state,
    getters,
    mutations,

    actions: {
      async load ({ commit }) {
        if (api && api.applicationList) {
          return api.applicationList({ sort: 'weight', incFlags: 0 })
            .then(({ set }) => commit('updateSet', set))
        }
      },

      async reorder ({ dispatch }, applicationIDs,) {
        return api.applicationReorder({ applicationIDs }).then(() => {
          return dispatch('load')
        })
      },

      async pin ({ dispatch }, { applicationID, ownedBy }) {
        return api.applicationFlagCreate({ applicationID, flag: 'pinned', ownedBy }).then(() => {
          return dispatch('load')
        }).catch(() => {})
      },

      async unpin ({ dispatch }, { applicationID, ownedBy }) {
        return api.applicationFlagDelete({ applicationID, flag: 'pinned', ownedBy }).then(() => {
          return dispatch('load')
        }).catch(() => {})
      },
    },
  }
}

```



## Overview

This is a javascript file.

This file contains 60 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

