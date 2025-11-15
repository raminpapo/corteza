# page-block.test.ts

## File Metadata
- **Path**: `lib/js/src/compose/types/page-block/calendar/page-block.test.ts`
- **Size**: 1,065 bytes
- **Language**: typescript
- **Lines**: 27

## Source Code

```typescript
import { expect } from 'chai'
import { PageBlockCalendar } from './page-block'

describe(__filename, () => {
  describe('check namespace casting', () => {
    it('simple assignment', () => {
      const cal = new PageBlockCalendar({
        title: 'My Calendar',
        options: {
          defaultView: 'month',
          feeds: [
            { endField: 'EndDateTime', moduleID: '69055788747849745', startField: 'ActivityDate', titleField: 'Subject' },
            { endField: null, moduleID: '69055789049839633', startField: 'ActivityDate', titleField: 'Subject' },
          ],
          header: { views: ['timeGridWeek', 'dayGridMonth', 'timeGridDay', 'dayGridMonth', 'month'] },
        },
        style: { variants: { bodyBg: 'white', border: 'dark', headerBg: 'white', headerText: 'dark' } },
        kind: 'Calendar',
        xywh: [0, 0, 6, 14],
      },
      )

      expect(cal.getHeader()).to.have.property('center').equal('title')
      expect(cal.getHeader()).to.have.property('right').equal('dayGridMonth,timeGridWeek,timeGridDay')
    })
  })
})

```



## Overview

This is a typescript file.

This file contains 27 lines of typescript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

