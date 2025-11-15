# block.js

## File Metadata
- **Path**: `client/web/compose/src/lib/block.js`
- **Size**: 267 bytes
- **Language**: javascript
- **Lines**: 8

## Source Code

```javascript
import { NoID } from '@cortezaproject/corteza-js'
/**
  * If block has no ID, it is a new block and we need to use tempID
  * to find it in the list of blocks.
*/
export function fetchID (block) {
  return block.blockID === NoID ? block.meta.tempID : block.blockID
}

```



## Overview



This file contains 8 lines of javascript code.

## Detailed Analysis

**Exports**: fetchID

**Functions**: fetchID

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

