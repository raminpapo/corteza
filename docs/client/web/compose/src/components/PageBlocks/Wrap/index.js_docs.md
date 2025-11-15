# index.js

## File Metadata
- **Path**: `client/web/compose/src/components/PageBlocks/Wrap/index.js`
- **Size**: 772 bytes
- **Language**: javascript
- **Lines**: 38

## Source Code

```javascript
import Vue from 'vue'
import { capitalize } from 'lodash'

import Card from './Card'
import Plain from './Plain'

const Registry = {
  Card,
  Plain,
}

const defaultWrap = 'Card'

/**
 * @param block {compose.PageBLock}
 * @returns component
 */
function GetWrapComponent ({ block }) {
  const { kind = defaultWrap } = block.style.wrap

  const cmpName = capitalize(kind)
  if (Object.hasOwnProperty.call(Registry, cmpName)) {
    return Registry[capitalize(cmpName)]
  }

  throw new Error('unknown wrap: ' + kind)
}

/**
 * Wraps page block with one of the configured (on page block options) components
 */
export default Vue.component('page-block', {
  functional: true,

  render (ce, ctx) {
    return ce(GetWrapComponent(ctx.props), ctx.data, ctx.children)
  },
})

```



## Overview

This is a javascript file.

This file contains 38 lines of javascript code.

## Detailed Analysis

**Functions**: GetWrapComponent

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

