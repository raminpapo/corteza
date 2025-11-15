# iframe.ts

## File Metadata
- **Path**: `lib/js/src/compose/types/page-block/iframe.ts`
- **Size**: 985 bytes
- **Language**: typescript
- **Lines**: 43

## Source Code

```typescript
import { PageBlock, PageBlockInput, Registry } from './base'
import { Apply } from '../../../cast'
import { PageBlockWrap } from './types'

const kind = 'IFrame'
interface Options {
  srcField: string;
  src: string;
  wrap: PageBlockWrap;
  refreshRate: number;
  showRefresh: boolean;
  magnifyOption: string;
}

const defaults: Readonly<Options> = Object.freeze({
  srcField: '',
  src: '',
  wrap: 'Plain',
  refreshRate: 0,
  showRefresh: false,
  magnifyOption: '',
})

export class PageBlockIFrame extends PageBlock {
  readonly kind = kind

  options: Options = { ...defaults }

  constructor (i?: PageBlockInput) {
    super(i)
    this.applyOptions(i?.options as Partial<Options>)
  }

  applyOptions (o?: Partial<Options>): void {
    if (!o) return

    Apply(this.options, o, String, 'srcField', 'src', 'wrap', 'magnifyOption')
    Apply(this.options, o, Number, 'refreshRate')
    Apply(this.options, o, Boolean, 'showRefresh')
  }
}

Registry.set(kind, PageBlockIFrame)

```



## Overview

This is a typescript file.

This file contains 43 lines of typescript code.

## Detailed Analysis

**Exports**: PageBlockIFrame

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

