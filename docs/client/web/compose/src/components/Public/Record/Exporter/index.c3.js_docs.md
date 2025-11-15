# index.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/Public/Record/Exporter/index.c3.js`
- **Size**: 704 bytes
- **Language**: javascript
- **Lines**: 29

## Source Code

```javascript
// eslint-disable-next-line
import { default as component } from './Configurator.vue'
import { compose } from '@cortezaproject/corteza-js'

// TypeError: this.module.systemFields is not a function"
const props = {
  allowJSON: true,
  allowCSV: true,
  module: new compose.Module(),
  preselectedFields: [],
  recordCount: 0,
  query: undefined,
  selection: [],
  filterRangeType: 'all',
  filterRangeBy: 'createdAt',
  dateRange: 'lastMonth',
  startDate: null,
  endDate: null,
  systemFields: ['ownedBy', 'createdAt', 'createdBy', 'updatedAt', 'updatedBy'],
  disabledTypes: ['User', 'File'],
}

export default {
  name: 'Configurator',
  group: ['Exporter'],
  component,
  props,
  controls: [],
}

```



## Overview

eslint-disable-next-line
TypeError: this.module.systemFields is not a function"

This file contains 29 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

