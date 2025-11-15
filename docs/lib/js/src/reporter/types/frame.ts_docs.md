# frame.ts

## File Metadata
- **Path**: `lib/js/src/reporter/types/frame.ts`
- **Size**: 598 bytes
- **Language**: typescript
- **Lines**: 35

## Source Code

```typescript
import { FilterDefinition } from './filter'

export interface FrameColumn {
  kind?: string;
  label?: string;
  name?: string;
  primary?: boolean;
  unique?: boolean;
}

export interface FramePaging {
  limit?: number;
  cursor?: string;
}

export class FrameDefinition {
  name?: string;
  source?: string;
  ref?: string;

  sort?: string;
  filter?: FilterDefinition;
  paging?: FramePaging

  refValue?: string;
  relColumn?: string;
  relSource?: string;

  columns?: Array<FrameColumn>;
  rows?: Array<string>;
}

export interface DefinitionOptions {
  [header: string]: FrameDefinition;
}

```



## Overview

This is a typescript file.

This file contains 35 lines of typescript code.

## Detailed Analysis

**Exports**: FrameDefinition

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

