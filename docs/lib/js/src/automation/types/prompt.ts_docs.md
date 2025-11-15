# prompt.ts

## File Metadata
- **Path**: `lib/js/src/automation/types/prompt.ts`
- **Size**: 527 bytes
- **Language**: typescript
- **Lines**: 23

## Source Code

```typescript
import { Apply, CortezaID, ISO8601Date, NoID } from '../../cast'

export class Prompt {
  public ref = ''
  public sessionID = NoID
  public stateID = NoID
  public createdAt?: Date = undefined
  public payload: any = undefined

  constructor (u?: Partial<Prompt>) {
    this.apply(u)
  }

  apply (u?: Partial<Prompt>): void {
    Apply(this, u, CortezaID, 'sessionID', 'stateID')
    Apply(this, u, String, 'ref')
    Apply(this, u, ISO8601Date, 'createdAt')

    if (u?.payload) {
      this.payload = u.payload
    }
  }
}

```



## Overview

This is a typescript file.

This file contains 23 lines of typescript code.

## Detailed Analysis

**Exports**: Prompt

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

