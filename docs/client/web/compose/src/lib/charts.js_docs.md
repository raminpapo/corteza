# charts.js

## File Metadata
- **Path**: `client/web/compose/src/lib/charts.js`
- **Size**: 576 bytes
- **Language**: javascript
- **Lines**: 21

## Source Code

```javascript
import { compose } from '@cortezaproject/corteza-js'

/**
 * Helper function to construct the proper chart sub type (if possible)
 * @param {compose.Chart} c Base chart object
 */
export function chartConstructor (c) {
  for (const r of c.config.reports) {
    for (const m of r.metrics) {
      if (m.type === 'funnel') {
        return new compose.FunnelChart(c)
      } else if (m.type === 'gauge') {
        return new compose.GaugeChart(c)
      } else if (m.type === 'radar') {
        return new compose.RadarChart(c)
      }
    }
  }

  return new compose.Chart(c)
}

```



## Overview



This file contains 21 lines of javascript code.

## Detailed Analysis

**Exports**: chartConstructor

**Functions**: to, chartConstructor

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

