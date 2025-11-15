# index.ts

## File Metadata
- **Path**: `lib/js/src/compose/types/module-field/index.ts`
- **Size**: 876 bytes
- **Language**: typescript
- **Lines**: 29

## Source Code

```typescript
import { ModuleField, Registry } from './base'
export { ModuleFieldBool } from './bool'
export { ModuleFieldDateTime } from './datetime'
export { ModuleFieldEmail } from './email'
export { ModuleFieldFile } from './file'
export { ModuleFieldSelect } from './select'
export { ModuleFieldNumber } from './number'
export { ModuleFieldRecord } from './record'
export { ModuleFieldString } from './string'
export { ModuleFieldUrl } from './url'
export { ModuleFieldUser } from './user'
export { ModuleFieldGeometry } from './geometry'

export function ModuleFieldMaker (i: { kind?: string }): ModuleField {
  if (!i.kind) {
    return new ModuleField(i)
  }

  if (!Registry.has(i.kind)) {
    throw new Error(`unknown module field kind '${i.kind}'`)
  }

  return new (Registry.get(i.kind) as typeof ModuleField)(i)
}

export {
  Registry as ModuleFieldRegistry,
  ModuleField,
}

```



## Overview

This is a typescript file.

This file contains 29 lines of typescript code.

## Detailed Analysis

**Exports**: ModuleFieldMaker

**Functions**: ModuleFieldMaker

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

