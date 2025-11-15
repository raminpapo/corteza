# Pagination.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/ModuleFields/Common/Pagination.c3.js`
- **Size**: 637 bytes
- **Language**: javascript
- **Lines**: 34

## Source Code

```javascript
// eslint-disable-next-line
import { default as component } from './Pagination.vue'
import { components } from '@cortezaproject/corteza-vue'
const { checkbox } = components.C3.controls

const props = {
  hasPrevPage: true,
  hasNextPage: true,
}

export default {
  name: 'Pagination',
  group: ['ModuleFields'],
  component,
  props,
  controls: [
    checkbox('HasPrevPage', 'hasPrevPage'),
    checkbox('HasNextPage', 'hasNextPage'),
  ],

  scenarios: [
    {
      label: 'Full form',
      props,
    },
    {
      label: 'Empty form',
      props: {
        hasPrevPage: false,
        hasNextPage: false,
      },
    },
  ],
}

```



## Overview

eslint-disable-next-line

This file contains 34 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

