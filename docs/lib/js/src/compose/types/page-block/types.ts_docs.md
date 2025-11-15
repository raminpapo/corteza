# types.ts

## File Metadata
- **Path**: `lib/js/src/compose/types/page-block/types.ts`
- **Size**: 905 bytes
- **Language**: typescript
- **Lines**: 31

## Source Code

```typescript
import { Apply, CortezaID } from '../../../cast'

export class Button {
  // Used when referring to Corredor automation script
  public script?: string = undefined

  // Used when referring to workflow with onManual trigger
  public workflowID?: string = undefined

  // Used when referring to a specific step (triggered by onManual trigger)
  public stepID?: string = undefined

  // resource type (copied from ui hook or from trigger)
  public resourceType?: string = undefined;

  // Can override hook's label
  public label?: string = undefined;

  // can override hook's variant
  public variant?: string = 'primary';

  public enabled = true;

  constructor (b: Partial<Button>) {
    Apply(this, b, Boolean, 'enabled')
    Apply(this, b, String, 'label', 'variant', 'script', 'resourceType')
    Apply(this, b, CortezaID, 'workflowID', 'stepID')
  }
}

export type PageBlockWrap = 'Plain' | 'Card'

```



## Overview

This is a typescript file.

This file contains 31 lines of typescript code.

## Detailed Analysis

**Exports**: Button

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

