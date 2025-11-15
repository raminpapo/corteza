# Reminder.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/PageBlocks/CalendarConfigurator/FeedSource/configs/Reminder.c3.js`
- **Size**: 507 bytes
- **Language**: javascript
- **Lines**: 33

## Source Code

```javascript
// eslint-disable-next-line
import { default as component } from './Reminder.vue'

const props = {
  feed: {
    options: { color: '#9d5c5c' },
  },
  modules: [],
}

export default {
  name: 'Reminder',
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
          options: { color: '#FFFFFF' },
        },
      },
    },
  ],
}

```



## Overview

eslint-disable-next-line

This file contains 33 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

