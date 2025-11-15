# sink.ts

## File Metadata
- **Path**: `lib/js/src/system/types/sink.ts`
- **Size**: 495 bytes
- **Language**: typescript
- **Lines**: 32

## Source Code

```typescript
import { merge } from 'lodash'

interface KVV {
  [key: string]: string[];
}

export class SinkRequest {
  method = ''
  path = ''
  host = ''
  header: KVV = {}
  query: KVV = {}
  postForm: KVV = {}
  username = ''
  password = ''
  remoteAddress = ''
  rawBody = ''

  constructor (r: Partial<SinkRequest> = {}) {
    merge(this, r)
  }
}

export class SinkResponse {
  status = 200
  header: KVV = {}
  body: unknown

  constructor (r: Partial<SinkResponse> = {}) {
    merge(this, r)
  }
}

```



## Overview

This is a typescript file.

This file contains 32 lines of typescript code.

## Detailed Analysis

**Exports**: SinkRequest, SinkResponse

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

