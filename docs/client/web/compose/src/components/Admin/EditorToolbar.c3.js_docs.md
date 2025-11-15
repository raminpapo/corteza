# EditorToolbar.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/Admin/EditorToolbar.c3.js`
- **Size**: 520 bytes
- **Language**: javascript
- **Lines**: 24

## Source Code

```javascript
// eslint-disable-next-line
import { default as component } from './EditorToolbar.vue'
import { components } from '@cortezaproject/corteza-vue'
const { checkbox } = components.C3.controls

const props = {
  backLink: {},
  hideDelete: false,
  hideSave: false,
  disableSave: false,
}

export default {
  name: 'Editor toolbar',
  group: ['Admin'],
  component,
  props,

  controls: [
    checkbox('Hide delete', 'hideDelete'),
    checkbox('Hide save', 'hideSave'),
    checkbox('Disable save', 'disableSave'),
  ],
}

```



## Overview

eslint-disable-next-line

This file contains 24 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

