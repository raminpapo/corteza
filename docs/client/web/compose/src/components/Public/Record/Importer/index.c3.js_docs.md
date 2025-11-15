# index.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/Public/Record/Importer/index.c3.js`
- **Size**: 879 bytes
- **Language**: javascript
- **Lines**: 39

## Source Code

```javascript
// eslint-disable-next-line
import { default as component } from './index.vue'
// import { components } from '@cortezaproject/corteza-vue'
// const { checkbox, input } = components.C3.controls

// "TypeError: Cannot read property 'recordImportInitEndpoint' of undefined
const props = {
  namespace: {},
  module: { name: 'Test module' },
}

export default {
  name: 'Importer WIP',
  group: ['Public Record'],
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
"TypeError: Cannot read property 'recordImportInitEndpoint' of undefined

This file contains 39 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

