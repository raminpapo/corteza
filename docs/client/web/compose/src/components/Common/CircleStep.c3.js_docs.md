# CircleStep.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/Common/CircleStep.c3.js`
- **Size**: 549 bytes
- **Language**: javascript
- **Lines**: 26

## Source Code

```javascript
// eslint-disable-next-line
import { default as component } from './CircleStep.vue'
import { components } from '@cortezaproject/corteza-vue'
const { checkbox, input } = components.C3.controls

const props = {
  done: true,
  disabled: false,
  optional: false,
  small: false,
  stepNumber: '111',
}

export default {
  name: 'Circle step',
  group: ['Common'],
  component,
  props,

  controls: [
    checkbox('Done', 'done'),
    checkbox('Disabled', 'disabled'),
    checkbox('Small', 'small'),
    input('Number of step', 'stepNumber'),
  ],
}

```



## Overview

eslint-disable-next-line

This file contains 26 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

