# content.ts

## File Metadata
- **Path**: `lib/js/src/compose/types/page-block/content.ts`
- **Size**: 667 bytes
- **Language**: typescript
- **Lines**: 33

## Source Code

```typescript
import { PageBlock, PageBlockInput, Registry } from './base'
import { Apply } from '../../../cast'

const kind = 'Content'

interface Options {
  body: string;
  magnifyOption: string
}

const defaults: Readonly<Options> = Object.freeze({
  body: '',
  magnifyOption: '',
})

export class PageBlockContent extends PageBlock {
  readonly kind = kind

  options: Options = { ...defaults }

  constructor (i?: PageBlockInput) {
    super(i)
    this.applyOptions(i?.options as Partial<Options>)
  }

  applyOptions (o?: Partial<Options>): void {
    if (!o) return

    Apply(this.options, o, String, 'body', 'magnifyOption')
  }
}

Registry.set(kind, PageBlockContent)

```



## Overview

This is a typescript file.

This file contains 33 lines of typescript code.

## Detailed Analysis

**Exports**: PageBlockContent

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

