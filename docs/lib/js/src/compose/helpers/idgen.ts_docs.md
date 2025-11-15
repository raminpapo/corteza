# idgen.ts

## File Metadata
- **Path**: `lib/js/src/compose/helpers/idgen.ts`
- **Size**: 160 bytes
- **Language**: typescript
- **Lines**: 4

## Source Code

```typescript
export function generateUID (): string {
  const uid = Math.random().toString(36).substring(2) + (new Date()).getTime().toString(36)
  return `tempID-${uid}`
}

```



## Overview

This is a typescript file.

This file contains 4 lines of typescript code.

## Detailed Analysis

**Exports**: generateUID

**Functions**: generateUID

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

