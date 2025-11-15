# url.ts

## File Metadata
- **Path**: `lib/vue/src/libs/url.ts`
- **Size**: 782 bytes
- **Language**: typescript
- **Lines**: 39

## Source Code

```typescript
import qs from 'qs'

const baseQsConfig = {
  arrayFormat: 'brackets',
  encode: false,
}

/**
 * Little URL helper
 *
 * We need it to handle relative URLs, especially ones w/o schema
 */
export function Make ({ url = '', query = {}, hash = '', ref = window.location.toString(), config = {} }): string {
  let u

  if (/^http(s)?:\/\//.test(url)) {
    u = new URL(url)
  } else if (/^\/\//.test(url)) {
    u = new URL(ref)
    u.href = `${u.protocol}${url}`
  } else {
    // Construct full relative URL from path
    u = new URL(ref)
    u.pathname = url
  }

  if (hash) {
    u.hash = hash
  }

  // TypeScript somehow thinks that 'brackets' is not a string.
  // @ts-ignore
  u.search = qs.stringify(query, {
    ...baseQsConfig,
    ...config,
  })

  return u.toString()
}

```



## Overview

This is a typescript file.

This file contains 39 lines of typescript code.

## Detailed Analysis

**Exports**: Make

**Functions**: Make

## Related Files

- Test: [url.test.ts](./url.test.ts_docs.md)

## Usage & Examples

No usage examples found in source.

