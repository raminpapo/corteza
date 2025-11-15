# index.js

## File Metadata
- **Path**: `client/web/reporter/src/components/Report/Blocks/DisplayElements/Viewers/index.js`
- **Size**: 856 bytes
- **Language**: javascript
- **Lines**: 42

## Source Code

```javascript
import Vue from 'vue'
import { capitalize } from 'lodash'
import { components } from '@cortezaproject/corteza-vue'

const {
  CReportChart,
  CReportMetric,
  CReportTable,
  CReportText,
} = components

/**
 * List of all known display element components
 *
 */
const Registry = {
  Chart: CReportChart,
  Metric: CReportMetric,
  Table: CReportTable,
  Text: CReportText,
}

function GetComponent ({ displayElement }) {
  if (!displayElement) {
    throw new Error('displayElement prop missing')
  }

  const { kind } = displayElement
  if (Object.hasOwnProperty.call(Registry, capitalize(kind))) {
    return Registry[kind]
  }

  throw new Error('unknown displayElement kind: ' + kind)
}

export default Vue.component('display-element', {
  functional: true,

  render (ce, ctx) {
    return ce(GetComponent(ctx.props), ctx.data, ctx.children)
  },
})

```



## Overview

This is a javascript file.

This file contains 42 lines of javascript code.

## Detailed Analysis

**Functions**: GetComponent

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

