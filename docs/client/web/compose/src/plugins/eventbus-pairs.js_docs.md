# eventbus-pairs.js

## File Metadata
- **Path**: `client/web/compose/src/plugins/eventbus-pairs.js`
- **Size**: 647 bytes
- **Language**: javascript
- **Lines**: 39

## Source Code

```javascript
const stdEventTypes = [
  'onManual',
]

const recordPageEventTypes = [
  'beforeFormSubmit',
  'onFormSubmitError',
  'afterFormSubmit',
  'beforeDelete',
  'afterDelete',
  'beforeUndelete',
  'afterUndelete',
]

export default {
  compose: [
    ...stdEventTypes,
  ],
  'compose:namespace': [
    ...stdEventTypes,
  ],
  'compose:module': [
    ...stdEventTypes,
  ],
  'compose:record': [
    ...stdEventTypes,
  ],
  'ui:compose:record-page': [
    ...stdEventTypes,
    ...recordPageEventTypes,
  ],
  'ui:compose:admin-record-page': [
    ...stdEventTypes,
    ...recordPageEventTypes,
  ],
  'ui:compose': [
    ...stdEventTypes,
  ],
}

```



## Overview

This is a javascript file.

This file contains 39 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

