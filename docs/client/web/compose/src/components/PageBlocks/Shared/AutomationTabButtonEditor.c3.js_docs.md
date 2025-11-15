# AutomationTabButtonEditor.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/PageBlocks/Shared/AutomationTabButtonEditor.c3.js`
- **Size**: 694 bytes
- **Language**: javascript
- **Lines**: 40

## Source Code

```javascript
// eslint-disable-next-line
import { default as component } from './AutomationTabButtonEditor.vue'
import { components } from '@cortezaproject/corteza-vue'
const { input } = components.C3.controls

const props = {
  button: {
    label: 'Dummy',
    variant: 'danger',
  },
  script: {},
  trigger: {},
}

export default {
  name: 'Automation editor',
  group: ['PageBlocks', 'Shared'],
  component,
  props,
  controls: [
    input('Label', 'button.label'),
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
        button: {
          label: '',
          variant: '',
        },
      },
    },
  ],
}

```



## Overview

eslint-disable-next-line

This file contains 40 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

