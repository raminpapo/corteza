# sysFields.js

## File Metadata
- **Path**: `client/web/admin/src/lib/sysFields.js`
- **Size**: 473 bytes
- **Language**: javascript
- **Lines**: 17

## Source Code

```javascript
export function getSystemFields (r) {
  const fields = [
    'createdAt',
    'updatedAt',
    'deletedAt',
    'archivedAt',
    'suspendedAt',
    'lastUsedAt',
    'completedAt',
    'createdBy',
  ]
  const viableFields = Object.keys(r).filter(f => fields.includes(f) && r[f])
  const systemFields = viableFields.map(f => f)
  return systemFields
}

export const kebabize = (str) => str.replace(/[A-Z]+(?![a-z])|[A-Z]/g, ($, ofs) => (ofs ? '-' : '') + $.toLowerCase())

```



## Overview

This is a javascript file.

This file contains 17 lines of javascript code.

## Detailed Analysis

**Exports**: getSystemFields, kebabize

**Functions**: getSystemFields

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

