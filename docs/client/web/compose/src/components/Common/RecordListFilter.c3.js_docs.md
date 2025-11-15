# RecordListFilter.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/Common/RecordListFilter.c3.js`
- **Size**: 599 bytes
- **Language**: javascript
- **Lines**: 31

## Source Code

```javascript
// eslint-disable-next-line
import { default as component } from './RecordListFilter.vue'
import { compose } from '@cortezaproject/corteza-js'

const props = {
  selectedField: { name: 'CaseNumber' },
  namespace: new compose.Namespace(),
  module: new compose.Module({
    fields: [
      {
        isMulti: false,
        label: 'Account Name',
        name: 'AccountId',
      },
    ],
  }),
  recordListFilter: [{
    groupCondition: '',
    filter: [{
      name: '',
    }],
  }],
}

export default {
  name: 'Record list filter',
  group: ['Common'],
  component,
  props,
  controls: [],
}

```



## Overview

eslint-disable-next-line

This file contains 31 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

