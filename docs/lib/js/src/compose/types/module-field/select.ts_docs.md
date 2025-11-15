# select.ts

## File Metadata
- **Path**: `lib/js/src/compose/types/module-field/select.ts`
- **Size**: 1,511 bytes
- **Language**: typescript
- **Lines**: 57

## Source Code

```typescript
// @todo option to allow multiple entries
// @todo option to allow duplicates
import { ModuleField, Registry, Options, defaultOptions } from './base'
import { Apply } from '../../../cast'
import { AreStrings } from '../../../guards'

const kind = 'Select'

interface SelectOptions extends Options {
  options: Array<string | { value: string; text?: string }>;
  selectType: string;
  multiDelimiter: string;
  isUniqueMultiValue: boolean;
}

const defaults = (): Readonly<SelectOptions> => Object.freeze({
  ...defaultOptions(),
  options: [],
  selectType: 'default',
  multiDelimiter: '\n',
  isUniqueMultiValue: false,
})

export class ModuleFieldSelect extends ModuleField {
  readonly kind = kind

  options: SelectOptions = { ...defaults() }

  constructor (i?: Partial<ModuleFieldSelect>) {
    super(i)
    this.applyOptions(i?.options)
  }

  applyOptions (o?: Partial<SelectOptions>): void {
    if (!o) return
    super.applyOptions(o)

    Apply(this.options, o, String, 'selectType', 'multiDelimiter')
    Apply(this.options, o, Boolean, 'isUniqueMultiValue')

    if (o.options) {
      let opt: Array<{ value: string; text: string }> = []

      if (AreStrings(o.options)) {
        opt = o.options
          .map(value => ({ value, text: value }))
      } else {
        opt = (o.options as Array<{ value: string; text?: string }>)
          .map(({ value, text }) => ({ value, text: text || value }))
      }

      this.options.options = opt
    }
  }
}

Registry.set(kind, ModuleFieldSelect)

```



## Overview

@todo option to allow multiple entries
@todo option to allow duplicates

This file contains 57 lines of typescript code.

## Detailed Analysis

**Exports**: ModuleFieldSelect

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

