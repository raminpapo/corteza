# CApplicationEditorUnify.c3.js

## File Metadata
- **Path**: `client/web/admin/src/components/Application/CApplicationEditorUnify.c3.js`
- **Size**: 957 bytes
- **Language**: javascript
- **Lines**: 52

## Source Code

```javascript
import { default as component } from './CApplicationEditorUnify.vue'
import { components } from '@cortezaproject/corteza-vue'
const { checkbox } = components.C3.controls

const props = {
  application: {},

  unify: {
    config: '"data"',
    listed: true,
    logo: '/applications/low-code-platform.png',
    pinned: false,
    name: 'Namespaces',
    url: '/compose',
  },

  canPin: true,
  processing: false,
  success: false,
  canCreate: true,
}

export default {
  name: 'Editor unify',
  group: ['Applications'],
  component,
  props,

  controls: [
    checkbox('Processing', 'processing'),
    checkbox('Success', 'success'),
  ],

  scenarios: [
    { label: 'Full form',
      props,
    },
    { label: 'Empty form',
      props: {
        ...props,
        unify: {
          ...props.unify,
          listed: false,
          name: '',
          config: '',
        },
        canPin: false,
        canCreate: false,
      },
    },
  ],
}

```



## Overview

This is a javascript file.

This file contains 52 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

