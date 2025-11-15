# webapp-ctx.ts

## File Metadata
- **Path**: `lib/vue/src/corredor/webapp-ctx.ts`
- **Size**: 388 bytes
- **Language**: typescript
- **Lines**: 18

## Source Code

```typescript
import { corredor } from '@cortezaproject/corteza-js'
import pino from 'pino'

/**
 * Bare-minimum webapp helper
 */
export default class WebappCtx extends corredor.Ctx {
  constructor (args: corredor.BaseArgs) {
    super(args, pino(), {})
  }

  /**
   * Clones context and uses new arguments
   */
  withArgs (args: corredor.BaseArgs): WebappCtx {
    return new WebappCtx(args)
  }
}

```



## Overview



This file contains 18 lines of typescript code.

## Detailed Analysis

**Exports**: WebappCtx

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

