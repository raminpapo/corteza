# utils.ts

## File Metadata
- **Path**: `lib/vue/src/components/prompts/utils.ts`
- **Size**: 462 bytes
- **Language**: typescript
- **Lines**: 17

## Source Code

```typescript
import { automation } from '@cortezaproject/corteza-js'

export function pVal<T = unknown> (vars: automation.Vars, k: string, def?: T): T | undefined {
  if (vars && vars[k] && vars[k]['@value'] !== undefined) {
    return vars[k]['@value']
  }

  return def
}

export function pType (vars: automation.Vars, k: string, def?: string): string | undefined {
  if (vars && vars[k] && vars[k]['@type'] !== undefined) {
    return vars[k]['@type']
  }

  return def
}

```



## Overview

This is a typescript file.

This file contains 17 lines of typescript code.

## Detailed Analysis

**Exports**: pVal, pType

**Functions**: pVal, pType

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

