# WorkflowEditor.c3.js

## File Metadata
- **Path**: `client/web/workflow/src/components/WorkflowEditor.c3.js`
- **Size**: 858 bytes
- **Language**: javascript
- **Lines**: 48

## Source Code

```javascript
import { default as component } from './WorkflowEditor.vue'
import { components } from '@cortezaproject/corteza-vue'
const { checkbox } = components.C3.controls

const props = {
  workflowObject: {
    workflowID: '',
    handle: 'handle',
    meta: {
      name: 'Name',
      description: 'desc',
    },
    enabled: true,
  },
  workflowTriggers: [],
  changeDetected: false,
  canCreate: true,
}

export default {
  name: 'Workflow editor',
  group: ['Root components'],
  component,
  props,

  controls: [
    checkbox('CanCreate', 'canCreate'),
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
        workflowObject: {
          ...props.workflowObject,
          enabled: false,
          name: '',
        },
        canCreate: false,
      },
    },
  ],
}

```



## Overview

This is a javascript file.

This file contains 48 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

