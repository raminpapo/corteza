# base.ts

## File Metadata
- **Path**: `lib/js/src/reporter/types/display-elements/base.ts`
- **Size**: 924 bytes
- **Language**: typescript
- **Lines**: 39

## Source Code

```typescript
import { Apply, CortezaID, NoID } from '../../../cast'
import { merge } from 'lodash'

export type PartialDisplayElement = Partial<DisplayElement>
export type DisplayElementInput = DisplayElement | PartialDisplayElement

export class DisplayElement {
  public elementID = NoID
  public name = ''
  public description = ''

  public options = {}
  public meta = {
    size: undefined,
  }

  kind = ''

  constructor (de: PartialDisplayElement = {}) {
    this.apply(de)
  }

  apply (de?: DisplayElement | PartialDisplayElement): void {
    if (!de) return

    Apply(this, de, String, 'name', 'description')
    Apply(this, de, CortezaID, 'elementID')

    if (de.options) {
      this.options = merge({}, this.options, de.options)
    }

    if (de.meta) {
      this.meta = merge({}, this.meta, de.meta)
    }
  }
}

export const Registry = new Map<string, typeof DisplayElement>()

```



## Overview

This is a typescript file.

This file contains 39 lines of typescript code.

## Detailed Analysis

**Exports**: DisplayElement, Registry

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

