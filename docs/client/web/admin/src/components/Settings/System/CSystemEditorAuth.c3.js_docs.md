# CSystemEditorAuth.c3.js

## File Metadata
- **Path**: `client/web/admin/src/components/Settings/System/CSystemEditorAuth.c3.js`
- **Size**: 860 bytes
- **Language**: javascript
- **Lines**: 41

## Source Code

```javascript
import { default as component } from './CSystemEditorAuth.vue'
import { components } from '@cortezaproject/corteza-vue'
const { checkbox } = components.C3.controls

const props = {
  settings: {
    'auth.internal.enabled': true,
    'auth.internal.signup.enabled': true,
  },
  processing: false,
  success: false,
  canManage: true,
}

export default {
  name: 'System editor auth',
  group: ['Settings'],
  component,
  props,
  controls: [
    checkbox('Processing', 'processing'),
    checkbox('Success', 'success'),
    checkbox('CanManage', 'canManage'),
  ],

  scenarios: [
    { label: 'Full form',
      props,
    },
    { label: 'Empty form',
      props: {
        ...props,
        settings: {
          'auth.internal.enabled': false,
          'auth.internal.signup.enabled': false,
        },
        canManage: false,
      },
    },
  ],
}

```



## Overview

This is a javascript file.

This file contains 41 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

