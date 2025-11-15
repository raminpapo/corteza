# Tree.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/Admin/Page/Tree.c3.js`
- **Size**: 1,422 bytes
- **Language**: javascript
- **Lines**: 69

## Source Code

```javascript
// eslint-disable-next-line
import { default as component } from './Tree.vue'
import { compose } from '@cortezaproject/corteza-js'
// import { components } from '@cortezaproject/corteza-vue'
// const { checkbox, input } = components.C3.controls

// TypeError: Cannot read property 'getters' of undefined at VueComponent.mappedGetter
const props = {
  namespace: new compose.Namespace({
    canCreatePage: true,
    canGrant: true,
    namespaceID: '',
  }),
  value: [
    {
      pageID: '44444444444',
      moduleID: '324234324',
      title: 'Home',
      handle: 'Home',
      visible: true,
      canGrant: true,
      canUpdatePage: true,
      blocks: [{
        kind: 'RecordList',
        title: 'My New Leads',
      }],
    },
    {
      pageID: '456454644444',
      moduleID: '004234324',
      title: 'Test',
      handle: 'Test',
      visible: true,
      canGrant: true,
      canUpdatePage: true,
      blocks: [{
        kind: 'RecordList',
        title: 'My New Leads',
      }],
    },
  ],
  parentID: '',
  level: 0,
}

export default {
  name: 'Tree WIP',
  group: ['Admin', 'Page'],
  component,
  props,
  controls: [],
  // controls: [
  //   checkbox('', ''),
  //   input(' of step', ''),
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
  //     },
  //   },
  // ],
}

```



## Overview

eslint-disable-next-line
import { components } from '@cortezaproject/corteza-vue'
const { checkbox, input } = components.C3.controls
TypeError: Cannot read property 'getters' of undefined at VueComponent.mappedGetter

This file contains 69 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

