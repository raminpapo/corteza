# base.test.ts

## File Metadata
- **Path**: `lib/js/src/compose/types/module-field/base.test.ts`
- **Size**: 277 bytes
- **Language**: typescript
- **Lines**: 13

## Source Code

```typescript
import { expect } from 'chai'
import { ModuleField } from './base'

describe('check module field casting', () => {
  it('simple assignment', () => {
    const f = new ModuleField({
      name: 'fname',
      kind: 'number',
    })

    expect(f.name).to.equal('fname')
  })
})

```



## Overview

This is a typescript file.

This file contains 13 lines of typescript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

