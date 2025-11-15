# bool.ts

## File Metadata
- **Path**: `lib/js/src/compose/types/module-field/bool.ts`
- **Size**: 1,019 bytes
- **Language**: typescript
- **Lines**: 48

## Source Code

```typescript
import { Capabilities, ModuleField, Registry, Options, defaultOptions } from './base'
import { Apply } from '../../../cast'

const kind = 'Bool'

interface BoolOptions extends Options {
  trueLabel: string;
  falseLabel: string;
  switch: boolean;
}

const defaults = (): Readonly<BoolOptions> => Object.freeze({
  ...defaultOptions(),
  trueLabel: '',
  falseLabel: '',
  switch: false,
})

export class ModuleFieldBool extends ModuleField {
  readonly kind = kind

  options: BoolOptions = { ...defaults() }

  constructor (i?: Partial<ModuleFieldBool>) {
    super(i)
    this.applyOptions(i?.options)
  }

  applyOptions (o?: Partial<BoolOptions>): void {
    if (!o) return
    super.applyOptions(o)

    Apply(this.options, o, String, 'trueLabel', 'falseLabel')
    Apply(this.options, o, Boolean, 'switch')
  }

  /**
   * Per module field type capabilities
   */
  public get cap (): Readonly<Capabilities> {
    return {
      ...super.cap,
      multi: false,
    }
  }
}

Registry.set(kind, ModuleFieldBool)

```



## Overview

This is a typescript file.

This file contains 48 lines of typescript code.

## Detailed Analysis

**Exports**: ModuleFieldBool

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

