# string.ts

## File Metadata
- **Path**: `lib/js/src/compose/types/module-field/string.ts`
- **Size**: 911 bytes
- **Language**: typescript
- **Lines**: 39

## Source Code

```typescript
import { ModuleField, Registry, Options, defaultOptions } from './base'
import { Apply } from '../../../cast'

const kind = 'String'

interface StringOptions extends Options {
  multiLine: boolean;
  useRichTextEditor: boolean;
  multiDelimiter: string;
}

const defaults = (): Readonly<StringOptions> => Object.freeze({
  ...defaultOptions(),
  multiLine: false,
  useRichTextEditor: false,
  multiDelimiter: '\n',
})

export class ModuleFieldString extends ModuleField {
  readonly kind = kind

  options: StringOptions = { ...defaults() }

  constructor (i?: Partial<ModuleFieldString>) {
    super(i)

    this.applyOptions(i?.options)
  }

  applyOptions (o?: Partial<StringOptions>): void {
    if (!o) return
    super.applyOptions(o)

    Apply(this.options, o, String, 'multiDelimiter')
    Apply(this.options, o, Boolean, 'multiLine', 'useRichTextEditor')
  }
}

Registry.set(kind, ModuleFieldString)

```



## Overview

This is a typescript file.

This file contains 39 lines of typescript code.

## Detailed Analysis

**Exports**: ModuleFieldString

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

