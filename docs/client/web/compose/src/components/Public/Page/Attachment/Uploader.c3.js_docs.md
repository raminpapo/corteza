# Uploader.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/Public/Page/Attachment/Uploader.c3.js`
- **Size**: 891 bytes
- **Language**: javascript
- **Lines**: 41

## Source Code

```javascript
// eslint-disable-next-line
import { default as component } from './Uploader.vue'
// import { components } from '@cortezaproject/corteza-vue'
// const { checkbox, input } = components.C3.controls

// Cannot read property 'accessToken' of undefined
const props = {
  endpoint: 'Endpoint',
  acceptedFiles: [],
  maxFilesize: 50,
  label: 'Label',
}

export default {
  name: 'Attachment uploader WIP',
  group: ['Public'],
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
Cannot read property 'accessToken' of undefined

This file contains 41 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

