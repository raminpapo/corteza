# index.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/Public/Page/Attachment/index.c3.js`
- **Size**: 989 bytes
- **Language**: javascript
- **Lines**: 46

## Source Code

```javascript
// eslint-disable-next-line
import { default as component } from './index.vue'
// import { components } from '@cortezaproject/corteza-vue'
// const { checkbox, input } = components.C3.controls

// Property or method "isImage" is not defined on the instance but referenced during render
const props = {
  kind: '',
  mode: 'list',
  value: {
    download: 'dfs',
    name: 'ss',
    size: 32,
    changedAt: 'dfc',
    previewUrl: 'fsdfs',
  },
}

export default {
  name: 'Index WIP',
  group: ['Public', 'Attachment'],
  component,
  props,
  controls: [],
  // controls: [
  //   checkbox('Done', 'done'),
  //   checkbox('Disabled', 'disabled'),
  //   checkbox('Small', 'small'),
  //   input('Number of step', 'stepNumber'),
  // ],

  // scenarios: [
  //   {
  //     label: 'Full form',
  //     props,
  //   },
  //   {
  //     label: 'Empty form',
  //     props: {
  //       ...props,
  //       canGrant: false,
  //       hasRecords: false,
  //     },
  //   },
  // ],
}

```



## Overview

eslint-disable-next-line
import { components } from '@cortezaproject/corteza-vue'
const { checkbox, input } = components.C3.controls
Property or method "isImage" is not defined on the instance but referenced during render

This file contains 46 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

