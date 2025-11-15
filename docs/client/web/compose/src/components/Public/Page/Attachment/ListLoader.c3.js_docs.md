# ListLoader.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/Public/Page/Attachment/ListLoader.c3.js`
- **Size**: 556 bytes
- **Language**: javascript
- **Lines**: 25

## Source Code

```javascript
// eslint-disable-next-line
import { default as component } from './ListLoader.vue'
import { compose } from '@cortezaproject/corteza-js'

// TypeError: Cannot read property 'attachmentRead' of undefined
const props = {
  enableDelete: true,
  enableOrder: true,
  namespace: new compose.Namespace({
    namespaceID: '',
    attachmentID: '',
  }),
  kind: 'page',
  mode: 'list',
  set: ['244165968555671554'],
  hideFileName: false,
}

export default {
  name: 'List loader WIP',
  group: ['Public', 'Attachment'],
  component,
  props,
  controls: [],
}

```



## Overview

eslint-disable-next-line
TypeError: Cannot read property 'attachmentRead' of undefined

This file contains 25 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

