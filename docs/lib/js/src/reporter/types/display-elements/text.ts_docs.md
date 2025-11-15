# text.ts

## File Metadata
- **Path**: `lib/js/src/reporter/types/display-elements/text.ts`
- **Size**: 674 bytes
- **Language**: typescript
- **Lines**: 31

## Source Code

```typescript
import { DisplayElement, DisplayElementInput, Registry } from './base'
import { Apply } from '../../../cast'

const kind = 'Text'

interface Options {
  value: string;
}

const defaults: Readonly<Options> = Object.freeze({
  value: 'Sample text...',
})

export class DisplayElementText extends DisplayElement {
  readonly kind = kind

  options: Options = { ...defaults }

  constructor (i?: DisplayElementInput) {
    super(i)
    this.applyOptions(i?.options as Partial<Options>)
  }

  applyOptions (o?: Partial<Options>): void {
    if (!o) return

    Apply(this.options, o, String, 'value')
  }
}

Registry.set(kind, DisplayElementText)

```



## Overview

This is a typescript file.

This file contains 31 lines of typescript code.

## Detailed Analysis

**Exports**: DisplayElementText

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

