# CalendarDisplay.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/PageBlocks/CalendarConfigurator/CalendarDisplay.c3.js`
- **Size**: 1,092 bytes
- **Language**: javascript
- **Lines**: 55

## Source Code

```javascript
// eslint-disable-next-line
import { default as component } from './CalendarDisplay.vue'
import { compose } from '@cortezaproject/corteza-js'

const props = {
  block: new compose.PageBlock({
    options: {
      header: {
        hide: false,
        hidePrevNext: 'true',
        hideTitle: true,
        hideToday: true,
      },
      defaultView: 'dayGridMonth',
    },
  }),
  blockIndex: 7,
  mode: 'configurator',
  module: null,
  namespace: new compose.Namespace(),
  page: new compose.Page(),
  record: null,
}

export default {
  name: 'Calendar display',
  group: ['PageBlocks', 'Calendar configurator'],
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
        block: new compose.PageBlock({
          options: {
            header: {
              hide: false,
              hidePrevNext: 'false',
              hideTitle: false,
              hideToday: false,
            },
            defaultView: '',
          },
        }),
      },
    },
  ],
}

```



## Overview

eslint-disable-next-line

This file contains 55 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

