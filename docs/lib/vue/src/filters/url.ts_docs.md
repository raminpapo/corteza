# url.ts

## File Metadata
- **Path**: `lib/vue/src/filters/url.ts`
- **Size**: 221 bytes
- **Language**: typescript
- **Lines**: 7

## Source Code

```typescript
export function checkValidURL (url: string): string {
  if (url.indexOf('://') > 0) { // do not modify the link if it has sth before "://"", e.g. ftp, http, etc.
    return url
  } else {
    return 'http://' + url
  }
}

```



## Overview

This is a typescript file.

This file contains 7 lines of typescript code.

## Detailed Analysis

**Exports**: checkValidURL

**Functions**: checkValidURL

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

