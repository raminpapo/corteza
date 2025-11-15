# eventbus.ts

## File Metadata
- **Path**: `lib/vue/src/plugins/eventbus.ts`
- **Size**: 266 bytes
- **Language**: typescript
- **Lines**: 8

## Source Code

```typescript
import { PluginFunction } from 'vue'
import { eventbus } from '@cortezaproject/corteza-js'

export default function (): PluginFunction<Partial<eventbus.Options>> {
  return function (Vue, opts): void {
    Vue.prototype.$EventBus = new eventbus.EventBus(opts)
  }
}

```



## Overview

This is a typescript file.

This file contains 8 lines of typescript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

