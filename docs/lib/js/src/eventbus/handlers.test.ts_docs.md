# handlers.test.ts

## File Metadata
- **Path**: `lib/js/src/eventbus/handlers.test.ts`
- **Size**: 704 bytes
- **Language**: typescript
- **Lines**: 16

## Source Code

```typescript
import { expect } from 'chai'
import { DummyHandler, Handler } from './handlers'

describe('handler', () => {
  it('should match compatible event', () => {
    const h = new Handler(DummyHandler, { eventTypes: ['e1'], resourceTypes: ['r1'] })
    expect(h.Match({ resourceType: 'r1', eventType: 'e1' })).to.equal(true)
  })

  it('should not match incompatible events', () => {
    const h = new Handler(DummyHandler, { eventTypes: ['e1'], resourceTypes: ['r1'] })
    expect(h.Match({ resourceType: 'r2', eventType: 'e1' })).to.equal(false)
    expect(h.Match({ resourceType: 'r1', eventType: 'e2' })).to.equal(false)
    expect(h.Match({ resourceType: 'r2', eventType: 'e2' })).to.equal(false)
  })
})

```



## Overview

This is a typescript file.

This file contains 16 lines of typescript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

