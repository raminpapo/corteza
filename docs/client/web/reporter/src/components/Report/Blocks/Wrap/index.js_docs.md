# index.js

## File Metadata
- **Path**: `client/web/reporter/src/components/Report/Blocks/Wrap/index.js`
- **Size**: 696 bytes
- **Language**: javascript
- **Lines**: 34

## Source Code

```javascript
import Vue from 'vue'
import { capitalize } from 'lodash'

import Card from './Card'

const Registry = {
  Card,
}

const defaultWrap = 'Card'

/**
 * @param block {reporter.Block}
 * @returns component
 */
function GetWrapComponent ({ block, wrap = defaultWrap }) {
  const cmpName = capitalize(wrap)
  if (Object.hasOwnProperty.call(Registry, cmpName)) {
    return Registry[capitalize(cmpName)]
  }

  throw new Error('unknown wrap: ' + wrap)
}

/**
 * Wraps page block with one of the configured (on page block options) components
 */
export default Vue.component('block', {
  functional: true,

  render (ce, ctx) {
    return ce(GetWrapComponent(ctx.props), ctx.data, ctx.children)
  },
})

```



## Overview

This is a javascript file.

This file contains 34 lines of javascript code.

## Detailed Analysis

**Functions**: GetWrapComponent

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

