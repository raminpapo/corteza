# counter.ts

## File Metadata
- **Path**: `server/webconsole/src/stores/counter.ts`
- **Size**: 267 bytes
- **Language**: typescript
- **Lines**: 16

## Source Code

```typescript
import { defineStore } from 'pinia'

export const useCounterStore = defineStore({
  id: 'counter',
  state: () => ({
    counter: 0
  }),
  getters: {
    doubleCount: (state) => state.counter * 2
  },
  actions: {
    increment() {
      this.counter++
    }
  }
})

```



## Overview

This is a typescript file.

This file contains 16 lines of typescript code.

## Detailed Analysis

**Exports**: useCounterStore

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

