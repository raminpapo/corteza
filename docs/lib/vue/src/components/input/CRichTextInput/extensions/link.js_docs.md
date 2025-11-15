# link.js

## File Metadata
- **Path**: `lib/vue/src/components/input/CRichTextInput/extensions/link.js`
- **Size**: 460 bytes
- **Language**: javascript
- **Lines**: 20

## Source Code

```javascript
/* eslint-disable @typescript-eslint/explicit-function-return-type */

import { Link as BaseLink } from 'tiptap-extensions'

/**
 * Extends original Link node to allow custom target attr
 */
export default class Link extends BaseLink {
  get schema () {
    const base = super.schema
    return {
      ...base,
      toDOM: node => ['a', {
        target: '_blank',
        ...node.attrs,
        rel: 'noopener noreferrer nofollow',
      }, 0],
    }
  }
}

```



## Overview

eslint-disable @typescript-eslint/explicit-function-return-type */


This file contains 20 lines of javascript code.

## Detailed Analysis

**Exports**: Link

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

