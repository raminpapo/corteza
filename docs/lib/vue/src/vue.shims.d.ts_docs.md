# vue.shims.d.ts

## File Metadata
- **Path**: `lib/vue/src/vue.shims.d.ts`
- **Size**: 393 bytes
- **Language**: typescript
- **Lines**: 16

## Source Code

```typescript

declare module '*.vue' {
  import Vue from 'vue'
  export default Vue
}

declare module 'vue/types/vue' {
  import { apiClients, EventBus } from '@cortezaproject/corteza-js'
  import { plugins } from './plugins'
  interface Vue {
    $SystemAPI: typeof apiClients.System;
    $ComposeAPI: typeof apiClients.Compose;
    $UIHooks: typeof plugins.UiHooks;
    $EventBus: typeof EventBus;
  }
}

```



## Overview

This is a typescript file.

This file contains 16 lines of typescript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

