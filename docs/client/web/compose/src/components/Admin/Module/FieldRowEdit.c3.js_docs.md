# FieldRowEdit.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/Admin/Module/FieldRowEdit.c3.js`
- **Size**: 1,584 bytes
- **Language**: javascript
- **Lines**: 72

## Source Code

```javascript
// eslint-disable-next-line
import { default as component } from './FieldRowEdit.vue'
import { compose } from '@cortezaproject/corteza-js'
import { components } from '@cortezaproject/corteza-vue'
const { checkbox } = components.C3.controls

const props = {
  value: {
    name: 'Name',
    label: 'Label',
    kind: 'String',
    cap: {
      configurable: true,
      multi: true,
      required: true,
      private: false,
    },
    isMulti: true,
    isRequired: true,
    fieldId: '453534534534343',
    isValid: true,
  },
  module: new compose.Module({
    namespaceID: '3242343234',
    moduleID: '999999442',
  }),
  isDuplicate: false,
  canGrant: true,
  hasRecords: false,
}

export default {
  name: 'Field row edit',
  group: ['Admin', 'Module'],
  component,
  props,
  controls: [
    checkbox('configurable', 'cap.configurable'),
    checkbox('multi', 'value.cap.multi'),
    checkbox('required', 'value.cap.required'),
    checkbox('private', 'value.cap.private'),
    checkbox('isMulti', 'value.isMulti'),
    checkbox('isRequired', 'value.isRequired'),
    checkbox('isValid', 'value.isValid'),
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
        canGrant: false,
        hasRecords: true,
        value: {
          cap: {
            configurable: false,
            multi: false,
            required: false,
            private: false,
          },
          isMulti: false,
          isRequired: false,
          isValid: false,
        },
      },
    },
  ],
}

```



## Overview

eslint-disable-next-line

This file contains 72 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

