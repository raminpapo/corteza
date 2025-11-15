# Grid.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/Common/Grid.c3.js`
- **Size**: 972 bytes
- **Language**: javascript
- **Lines**: 53

## Source Code

```javascript
// eslint-disable-next-line
import { default as component } from './Grid.vue'
import { components } from '@cortezaproject/corteza-vue'
const { checkbox } = components.C3.controls

const props = {
  editable: true,
  blocks: [
    {
      description: 'Description',
      kind: 'Chart',
      options: { chartID: '242313186186166275' },
      style: {
        variants: {
          bodyBg: 'white',
          border: 'primary',
          headerBg: 'white',
          headerText: 'primary',
        },
        title: 'Title',
        wrap: {
          kind: 'card',
        },
      },
      title: 'Leads by type',
      xywh: [9, 32, 3, 8],
    },
  ],
}

export default {
  name: 'Grid',
  group: ['Common'],
  component,
  props,
  controls: [
    checkbox('Editable', 'editable'),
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
        editable: false,
      },
    },
  ],
}

```



## Overview

eslint-disable-next-line

This file contains 53 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

