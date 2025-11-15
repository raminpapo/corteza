# feed.ts

## File Metadata
- **Path**: `lib/js/src/compose/types/page-block/geometry/feed.ts`
- **Size**: 1,078 bytes
- **Language**: typescript
- **Lines**: 49

## Source Code

```typescript
import { Apply, NoID } from '../../../../cast'
import { IsOf } from '../../../../guards'

interface FeedOptions {
  color: string;
  prefilter: string;
  moduleID: string;
}

export type FeedInput = Partial<Feed> | Feed

const defOptions = {
  moduleID: NoID,
  color: '#0B344E',
  prefilter: '',
}

/**
 * Feed class represents an event feed for the given calendar
 */
export default class Feed {
  public resource = 'compose:record'
  public titleField = ''
  public geometryField = ''
  public displayMarker = true
  public displayPolygon = false
  public options: FeedOptions = { ...defOptions }

  constructor (i?: FeedInput) {
    this.apply(i)
  }

  apply (i?: FeedInput): void {
    if (!i) return

    if (IsOf<Feed>(i, 'resource')) {
      Apply(this, i, String, 'resource', 'titleField', 'geometryField')
      Apply(this, i, Boolean, 'displayMarker', 'displayPolygon')

      if (i.options) {
        this.options = { ...this.options, ...i.options }
      }
    }
  }

  isValid (): boolean {
    return this.options.moduleID !== NoID && !!this.geometryField
  }
}

```



## Overview

This is a typescript file.

This file contains 49 lines of typescript code.

## Detailed Analysis

**Exports**: Feed

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

