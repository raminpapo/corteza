# eventbus.js

## File Metadata
- **Path**: `client/web/admin/src/mixins/eventbus.js`
- **Size**: 830 bytes
- **Language**: javascript
- **Lines**: 28

## Source Code

```javascript
import Vue from 'vue'
import { system } from '@cortezaproject/corteza-js'

// Fixes event with the used resourceType and extend with arguments
function fix (ev, resourceType, args) {
  return {
    ...ev,
    // Override with the resource type from the trigger
    resourceType,
    args,
  }
}

Vue.mixin({
  methods: {
    dispatchCortezaSystemEvent ({ script, resourceType }, args = {}) {
      this.$EventBus.Dispatch(fix(system.UserEvent(), resourceType, args), script)
    },

    dispatchCortezaSystemUserEvent ({ script, resourceType }, args) {
      this.$EventBus.Dispatch(fix(system.UserEvent(args.user), resourceType, args), script)
    },

    dispatchCortezaSystemRoleEvent ({ script, resourceType }, args) {
      this.$EventBus.Dispatch(fix(system.RoleEvent(args.role), resourceType, args), script)
    },
  },
})

```



## Overview

Fixes event with the used resourceType and extend with arguments

This file contains 28 lines of javascript code.

## Detailed Analysis

**Functions**: fix

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

