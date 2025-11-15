# social-feed.ts

## File Metadata
- **Path**: `lib/js/src/compose/types/page-block/social-feed.ts`
- **Size**: 1,164 bytes
- **Language**: typescript
- **Lines**: 49

## Source Code

```typescript
import { PageBlock, PageBlockInput, Registry } from './base'
import { Apply, CortezaID, NoID } from '../../../cast'

const kind = 'SocialFeed'
interface Options {
  moduleID: string;
  fields: unknown[];
  profileSourceField: string;
  profileUrl: string;
  showRefresh: boolean;
  refreshRate: number;
  magnifyOption: string;
}

const defaults: Readonly<Options> = Object.freeze({
  moduleID: NoID,
  fields: [],
  profileSourceField: '',
  profileUrl: '',
  showRefresh: false,
  refreshRate: 0,
  magnifyOption: '',
})

export class PageBlockSocialFeed extends PageBlock {
  readonly kind = kind

  options: Options = { ...defaults }

  constructor (i?: PageBlockInput) {
    super(i)
    this.applyOptions(i?.options as Partial<Options>)
  }

  applyOptions (o?: Partial<Options>): void {
    if (!o) return

    Apply(this.options, o, CortezaID, 'moduleID')
    Apply(this.options, o, String, 'profileSourceField', 'profileUrl', 'magnifyOption')
    Apply(this.options, o, Number, 'refreshRate')
    Apply(this.options, o, Boolean, 'showRefresh')

    if (o.fields) {
      this.options.fields = o.fields
    }
  }
}

Registry.set(kind, PageBlockSocialFeed)

```



## Overview

This is a typescript file.

This file contains 49 lines of typescript code.

## Detailed Analysis

**Exports**: PageBlockSocialFeed

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

