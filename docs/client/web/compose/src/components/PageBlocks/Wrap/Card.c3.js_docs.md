# Card.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/PageBlocks/Wrap/Card.c3.js`
- **Size**: 413 bytes
- **Language**: javascript
- **Lines**: 21

## Source Code

```javascript
// eslint-disable-next-line
import { default as component } from './Card.vue'
import { compose } from '@cortezaproject/corteza-js'

const props = {
  block: new compose.PageBlock({
    description: '',
    kind: 'Chart',
    title: 'Monthly sales',
    xywh: [4, 15, 4, 7],
  }),
  scrollableBody: true,
}

export default {
  name: 'Card',
  group: ['PageBlocks', 'Wrap'],
  component,
  props,
  controls: [],
}

```



## Overview

eslint-disable-next-line

This file contains 21 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

