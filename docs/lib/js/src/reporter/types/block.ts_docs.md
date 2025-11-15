# block.ts

## File Metadata
- **Path**: `lib/js/src/reporter/types/block.ts`
- **Size**: 1,070 bytes
- **Language**: typescript
- **Lines**: 41

## Source Code

```typescript
import { Apply, CortezaID, NoID } from '../../cast'
import { AreObjectsOf } from '../../guards'
import { DisplayElement, DisplayElementMaker } from './display-elements'

const defaultXYWH: () => [number, number, number, number] = () => [0, 0, 20, 15]

export class Block {
  public blockID = NoID
  public title = ''
  public description = ''
  public layout = 'horizontal'
  public elements: Array<DisplayElement> = []

  xywh: number[] = defaultXYWH()

  constructor (p: Partial<Block>) {
    if (!p) return

    Apply(this, p, String, 'title', 'description', 'layout')
    Apply(this, p, CortezaID, 'blockID')

    if (p.xywh) {
      if (!Array.isArray(p.xywh)) {
        throw new Error('xywh must be an array')
      }

      if (p.xywh.length !== 4) {
        throw new Error('xywh must have 4 elements')
      }

      this.xywh = p.xywh
    }

    if (p.elements) {
      this.elements = []
      if (AreObjectsOf<DisplayElement>(p.elements, 'kind')) {
        this.elements = p.elements.map((e: { kind: string }) => DisplayElementMaker(e))
      }
    }
  }
}

```



## Overview

This is a typescript file.

This file contains 41 lines of typescript code.

## Detailed Analysis

**Exports**: Block

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

