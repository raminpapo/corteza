# CResourceListStatusFilter.c3.js

## File Metadata
- **Path**: `client/web/admin/src/components/CResourceListStatusFilter.c3.js`
- **Size**: 672 bytes
- **Language**: javascript
- **Lines**: 28

## Source Code

```javascript
import { default as component } from './CResourceListStatusFilter'
import { components } from '@cortezaproject/corteza-vue'
const { input, select } = components.C3.controls

const options = [
  { value: '0', text: 'Excluded' },
  { value: '1', text: 'Inclusive' },
  { value: '2', text: 'Exclusive' },
]

const controls = [
  [
    input('Label', 'label'),
    select('Filter', 'value', options),
  ],
  [
    input('Excluded label', 'excluded-label'),
    input('Inclusive label', 'inclusive-label'),
    input('Exclusive label', 'exclusive-label'),
  ],
]

export default {
  name: 'Resource list status filter',
  group: ['Root components'],
  component,
  controls,
}

```



## Overview

This is a javascript file.

This file contains 28 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

