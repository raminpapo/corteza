# eventbus.test.ts

## File Metadata
- **Path**: `lib/js/src/eventbus/eventbus.test.ts`
- **Size**: 1,793 bytes
- **Language**: typescript
- **Lines**: 59

## Source Code

```typescript
import { EventBus } from './eventbus'
import { expect } from 'chai'
import { onManual } from './shared'

describe(__filename, () => {
  describe('dispatching', () => {
    let eb: EventBus

    beforeEach(() => {
      eb = new EventBus()
    })

    it('should not raise any errors when dispatching w/o any registered handlers', () => {
      eb.Dispatch({ resourceType: 'res1', eventType: 'ev1' })
    })

    it('should trigger registered handler', async () => {
      let guineapig = 0
      const t = { eventTypes: ['e1'], resourceTypes: ['r1'] }
      const h = async (): Promise<undefined> => {
        guineapig = 42
        return undefined
      }

      expect(guineapig).to.equal(0)
      eb.Register(h, t)
      await eb.Dispatch({ resourceType: 'r1', eventType: 'e1' })
      expect(guineapig).to.equal(42)
    })

    it('should exec registered handler (on Manual)', async () => {
      let guineapig = 0
      const t = { eventTypes: [onManual], resourceTypes: ['r1'], scriptName: 'sn1' }
      const h = async (): Promise<undefined> => {
        guineapig = 42
        return undefined
      }

      expect(guineapig).to.equal(0)
      eb.Register(h, t)
      await eb.Dispatch({ resourceType: 'r1', eventType: onManual }, 'sn1')
      expect(guineapig).to.equal(42)
    })

    it('should not exec registered handler (on Manual) on non-matching script', async () => {
      let guineapig = 0
      const t = { eventTypes: [onManual], resourceTypes: ['r1'], scriptName: 'sn-foo' }
      const h = async (): Promise<undefined> => {
        guineapig = 42
        return undefined
      }

      expect(guineapig).to.equal(0)
      eb.Register(h, t)
      await eb.Dispatch({ resourceType: 'r1', eventType: onManual }, 'sn1')
      expect(guineapig).to.equal(0)
    })
  })
})

```



## Overview

This is a typescript file.

This file contains 59 lines of typescript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

