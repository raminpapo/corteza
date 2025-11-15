# handle.ts

## File Metadata
- **Path**: `lib/vue/src/libs/handle.ts`
- **Size**: 399 bytes
- **Language**: typescript
- **Lines**: 18

## Source Code

```typescript
const re = /^[A-Za-z][0-9A-Za-z_\-.]*[A-Za-z0-9]$/

export const isValid = (h: string) => re.test(h)

// Used for state
export function handleState (h: string) {
  if (h) {
    return isValid(h) ? null : false
  }
}

export const classNamePattern = /^([a-zA-Z_][a-zA-Z0-9_-]*\s?)+$/

export function classState (str: string) {
  if (str) {
    return classNamePattern.test(str) ? null : false
  }
}

```



## Overview

This is a typescript file.

This file contains 18 lines of typescript code.

## Detailed Analysis

**Exports**: isValid, handleState, classNamePattern, classState

**Functions**: handleState, classState

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

