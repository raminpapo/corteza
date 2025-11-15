# Record.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/PageBlocks/CalendarConfigurator/FeedSource/configs/Record.c3.js`
- **Size**: 1,486 bytes
- **Language**: javascript
- **Lines**: 75

## Source Code

```javascript
// eslint-disable-next-line
import { default as component } from './Record.vue'

// TypeError: this.module.systemFields is not a function or its return value is not iterable
const props = {
  feed: {
    options: {
      color: '#9d5c5c',
      moduleID: '5555555',
      prefilter: '',
    },
    allDay: true,
    endField: 'LastViewedDate',
    startField: 'LastViewedDate',
    titleField: 'BillingCity',
  },
  modules: [
    {
      moduleID: '242313186336833539',
      handle: 'Pool',
      name: 'Pool',
      fields: [
        { label: 'Pool', name: 'Pool', kind: 'String' },
      ],
    },
    {
      moduleID: '242313186335633539',
      handle: 'Party',
      name: 'Party',
      fields: [
        { label: 'Party', name: 'Party', kind: 'String' },
      ],
    },
    {
      moduleID: '242356786336833539',
      handle: 'Cool',
      name: 'Cool',
      fields: [
        { label: 'Cool', name: 'Cool', kind: 'String' },
      ],
    },
  ],
}

export default {
  name: 'Record',
  group: ['PageBlocks', 'Feed Source'],
  component,
  props,
  controls: [],

  scenarios: [
    {
      label: 'Full form',
      props,
    },
    {
      label: 'Empty form',
      props: {
        ...props,
        feed: {
          options: {
            color: '#FFFFFF',
            moduleID: '5555555',
            prefilter: '',
          },
          allDay: false,
          endField: '',
          startField: '',
          titleField: '',
        },
      },
    },
  ],
}

```



## Overview

eslint-disable-next-line
TypeError: this.module.systemFields is not a function or its return value is not iterable

This file contains 75 lines of javascript code.

## Detailed Analysis

**Functions**: or

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

