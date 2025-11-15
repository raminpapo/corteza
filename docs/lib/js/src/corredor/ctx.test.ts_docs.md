# ctx.test.ts

## File Metadata
- **Path**: `lib/js/src/corredor/ctx.test.ts`
- **Size**: 877 bytes
- **Language**: typescript
- **Lines**: 31

## Source Code

```typescript
/* eslint-disable @typescript-eslint/ban-ts-ignore */

import { describe, it } from 'mocha'
import { expect } from 'chai'
import { Ctx } from './ctx'
import { User } from '../system'
// @ts-ignore
import pino from 'pino'

describe(__filename, () => {
  describe('context sanity check', () => {
    it('should have a valid getter', () => {
      const cscfg = { apiBaseURL: '' }
      const ctx = new Ctx(
        {
          $invoker: new User(),
          authToken: '',
        },
        pino(),
        { config: { cServers: { system: cscfg, compose: cscfg } } },
      )

      expect(ctx.console).to.not.be.undefined
      // expect(ctx.$authUser).to.not.be.undefined
      expect(ctx.SystemAPI).to.not.be.undefined
      expect(ctx.ComposeAPI).to.not.be.undefined
      expect(ctx.System).to.not.be.undefined
      expect(ctx.Compose).to.not.be.undefined
    })
  })
})

```



## Overview

eslint-disable @typescript-eslint/ban-ts-ignore */
@ts-ignore

This file contains 31 lines of typescript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

