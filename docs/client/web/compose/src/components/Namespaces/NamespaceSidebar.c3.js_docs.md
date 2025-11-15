# NamespaceSidebar.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/Namespaces/NamespaceSidebar.c3.js`
- **Size**: 450 bytes
- **Language**: javascript
- **Lines**: 24

## Source Code

```javascript
// eslint-disable-next-line
import { default as component } from './NamespaceSidebar.vue'

// TypeError: Cannot read property 'getters' of undefined
const props = {
  namespaces: [
    {
      namespaceID: '1111111111',
      meta: {
        subtitle: 'Subtitle',
        description: 'Lorem ipsum dolor',
      },
      name: 'CRM',
    },
  ],
}

export default {
  name: 'Sidebar',
  group: ['Namespaces'],
  component,
  props,
  controls: [],
}

```



## Overview

eslint-disable-next-line
TypeError: Cannot read property 'getters' of undefined

This file contains 24 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

