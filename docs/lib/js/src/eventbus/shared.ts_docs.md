# shared.ts

## File Metadata
- **Path**: `lib/js/src/eventbus/shared.ts`
- **Size**: 1,070 bytes
- **Language**: typescript
- **Lines**: 56

## Source Code

```typescript
import { ConstraintMatcher } from './constraints'

export interface Constraint {
  name?:
      string;
  op?:
      string;
  value:
      string[];
}

export const onManual = 'onManual'

export interface HandlerFn {
  (ev: Event): Promise<unknown>;
}

export interface Trigger {
  eventTypes: string[];
  resourceTypes: string[];
  weight?: number;
  constraints?: Constraint[];
  scriptName?: string;
}

interface SortableScript {
  weight: number;
}

export function scriptSorter (a: SortableScript, b: SortableScript): number {
  return a.weight - b.weight
}

interface EventMatcher {
  (c: ConstraintMatcher): boolean;
}

interface EventArgs { [_: string]: unknown }

export interface Event {
  resourceType: string;
  eventType: string;
  match?: EventMatcher;
  args?: EventArgs;
}

interface ResourceTypeGetter { resourceType: string }

export function GenericEventMaker<T extends ResourceTypeGetter> (t: T, eventType: string, match: EventMatcher, args: EventArgs): Event {
  return {
    resourceType: t.resourceType,
    eventType,
    match,
    args,
  }
}

```



## Overview

This is a typescript file.

This file contains 56 lines of typescript code.

## Detailed Analysis

**Exports**: onManual, scriptSorter, GenericEventMaker

**Functions**: scriptSorter, GenericEventMaker

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

