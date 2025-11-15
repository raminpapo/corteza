# def.ts

## File Metadata
- **Path**: `lib/vue/src/components/permissions/def.ts`
- **Size**: 652 bytes
- **Language**: typescript
- **Lines**: 24

## Source Code

```typescript
export const modalOpenEventName = 'c-permissions-modal-open'

interface ResourceParts {
  component: string;
  resourceType?: string;
  references: Array<string>;
  i18nPrefix: string;
}

/**
 * Splitting strings:
 *  - corteza::compose:moduleField/42/21/12
 *  - corteza::compose/42/21/12
 */
export function split (input: string): ResourceParts {
  const [tmp = '', references = ''] = input.split('/', 2)
  const [,, component, resourceType = undefined] = tmp.split(':')
  return {
    component,
    resourceType,
    references: references.split('/').filter(r => !!r),
    i18nPrefix: `resources.${component}.${resourceType || 'component'}`,
  }
}

```



## Overview

This is a typescript file.

This file contains 24 lines of typescript code.

## Detailed Analysis

**Exports**: modalOpenEventName, split

**Functions**: split

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

