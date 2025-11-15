# filter.js

## File Metadata
- **Path**: `client/web/workflow/src/lib/filter.js`
- **Size**: 357 bytes
- **Language**: javascript
- **Lines**: 13

## Source Code

```javascript
import { filter } from '@cortezaproject/corteza-vue'

export function objectSearchMaker (field, ...fields) {
  return function (opts, search) {
    return opts.filter(o => filter.Assert(o, search, field, ...fields))
  }
}

export function stringSearchMaker () {
  return function (opts, search) {
    return opts.filter(o => filter.Assert(o, search))
  }
}

```



## Overview

This is a javascript file.

This file contains 13 lines of javascript code.

## Detailed Analysis

**Exports**: objectSearchMaker, stringSearchMaker

**Functions**: objectSearchMaker, stringSearchMaker

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

