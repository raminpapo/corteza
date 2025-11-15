# Progress.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/Public/Record/Importer/Progress.c3.js`
- **Size**: 758 bytes
- **Language**: javascript
- **Lines**: 41

## Source Code

```javascript
// eslint-disable-next-line
import { default as component } from './Progress.vue'
import { components } from '@cortezaproject/corteza-vue'
const { checkbox } = components.C3.controls

// when !noPool => TypeError: Cannot read property 'recordImportProgress' of undefined
const props = {
  session: {
    progress: {
      completed: 0,
      entryCount: 1,
      failed: 0,
      finishedAt: null,
    },
  },
  noPool: false,
}

export default {
  name: 'Progress WIP',
  group: ['Public', 'Record'],
  component,
  props,
  controls: [
    checkbox('No pool', 'noPool'),
  ],

  scenarios: [
    {
      label: 'Full form',
      props,
    },
    {
      label: 'Empty form',
      props: {
        ...props,
        noPool: false,
      },
    },
  ],
}

```



## Overview

eslint-disable-next-line

This file contains 41 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

