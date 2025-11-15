# date.ts

## File Metadata
- **Path**: `lib/vue/src/filters/date.ts`
- **Size**: 301 bytes
- **Language**: typescript
- **Lines**: 12

## Source Code

```typescript
import { fmt } from '@cortezaproject/corteza-js'

export function locFullDateTime (d: unknown): string {
  // Thursday, September 4, 1986 8:30 PM
  // return moment(d).format('LLLL')
  return fmt.fullDateTime(d)
}

export function locDate (d: unknown): string {
  // 09/04/1986
  return fmt.date(d)
}

```



## Overview

This is a typescript file.

This file contains 12 lines of typescript code.

## Detailed Analysis

**Exports**: locFullDateTime, locDate

**Functions**: locFullDateTime, locDate

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

