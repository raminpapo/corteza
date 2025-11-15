# index.js

## File Metadata
- **Path**: `client/web/reporter/src/filters/index.js`
- **Size**: 134 bytes
- **Language**: javascript
- **Lines**: 6

## Source Code

```javascript
import Vue from 'vue'
import { filters } from '@cortezaproject/corteza-vue'

for (const n in filters) {
  Vue.filter(n, filters[n])
}

```



## Overview

This is a javascript file.

This file contains 6 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

