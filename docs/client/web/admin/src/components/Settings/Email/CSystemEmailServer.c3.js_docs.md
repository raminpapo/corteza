# CSystemEmailServer.c3.js

## File Metadata
- **Path**: `client/web/admin/src/components/Settings/Email/CSystemEmailServer.c3.js`
- **Size**: 480 bytes
- **Language**: javascript
- **Lines**: 23

## Source Code

```javascript
import { default as component } from './CSystemEmailServer.vue'
import { components } from '@cortezaproject/corteza-vue'
const { checkbox } = components.C3.controls

const props = {
  value: {},
  processing: false,
  success: false,
  disabled: false,
}

export default {
  name: 'Email server',
  group: ['Settings'],
  component,
  props,

  controls: [
    checkbox('Processing', 'processing'),
    checkbox('Success', 'success'),
    checkbox('Disabled', 'disabled'),
  ],
}

```



## Overview

This is a javascript file.

This file contains 23 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

