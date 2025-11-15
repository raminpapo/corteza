# number.ts

## File Metadata
- **Path**: `lib/js/src/formatting/number.ts`
- **Size**: 426 bytes
- **Language**: typescript
- **Lines**: 17

## Source Code

```typescript
import { currentLanguage } from './locale'

export function number (input: number, options: Intl.NumberFormatOptions = { maximumFractionDigits: 6 }): string {
  return new Intl.NumberFormat(currentLanguage(), options).format(input)
}

export function accountingNumber (value: number): string {
  if (value === 0) {
    return '-'
  }

  if (value < 0) {
    return `(${number(Math.abs(value))})`
  }

  return number(value)
}

```



## Overview

This is a typescript file.

This file contains 17 lines of typescript code.

## Detailed Analysis

**Exports**: number, accountingNumber

**Functions**: number, accountingNumber

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

