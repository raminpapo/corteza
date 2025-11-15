# textColor.js

## File Metadata
- **Path**: `lib/vue/src/components/input/CRichTextInput/extensions/textColor.js`
- **Size**: 648 bytes
- **Language**: javascript
- **Lines**: 37

## Source Code

```javascript
/* eslint-disable @typescript-eslint/explicit-function-return-type */

import { Mark } from 'tiptap'
import { updateMark } from 'tiptap-commands'

/**
 * Represents text's color
 */
export default class Color extends Mark {
  get name () {
    return 'color'
  }

  get schema () {
    return {
      attrs: {
        color: {},
      },
      parseDOM: [
        {
          style: 'color',
          getAttrs: color => ({ color }),
        },
      ],

      toDOM: node => [
        'span',
        { style: `color: ${node.attrs.color}` },
        0,
      ],
    }
  }

  commands ({ type }) {
    return (attr) => updateMark(type, attr)
  }
}

```



## Overview

eslint-disable @typescript-eslint/explicit-function-return-type */


This file contains 37 lines of javascript code.

## Detailed Analysis

**Exports**: Color

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

