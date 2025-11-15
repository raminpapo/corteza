# index.ts

## File Metadata
- **Path**: `lib/js/src/reporter/types/display-elements/index.ts`
- **Size**: 727 bytes
- **Language**: typescript
- **Lines**: 24

## Source Code

```typescript
import { DisplayElement, Registry } from './base'
export { DisplayElementChart, ChartOptionsMaker } from './chart'
export { DisplayElementTable } from './table'
export { DisplayElementText } from './text'
export { DisplayElementMetric } from './metric'

export function DisplayElementMaker<T extends DisplayElement> (i: { kind: string }): T {
  const DisplayElementTemp = Registry.get(i.kind)
  if (DisplayElementTemp === undefined) {
    throw new Error(`unknown display element kind '${i.kind}'`)
  }

  if (i instanceof DisplayElement) {
    // Get rid of the references
    i = JSON.parse(JSON.stringify(i))
  }

  return new DisplayElementTemp(i) as T
}

export {
  Registry as DisplayElementRegistry,
  DisplayElement,
}

```



## Overview

This is a typescript file.

This file contains 24 lines of typescript code.

## Detailed Analysis

**Exports**: DisplayElementMaker

**Functions**: DisplayElementMaker

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

