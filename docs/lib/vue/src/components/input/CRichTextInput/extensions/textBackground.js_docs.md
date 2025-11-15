# textBackground.js

## File Metadata
- **Path**: `lib/vue/src/components/input/CRichTextInput/extensions/textBackground.js`
- **Size**: 692 bytes
- **Language**: javascript
- **Lines**: 38

## Source Code

```javascript
/* eslint-disable @typescript-eslint/explicit-function-return-type */

import { Mark } from 'tiptap'
import { updateMark } from 'tiptap-commands'

/**
 * Represents text's background color
 */
export default class Background extends Mark {
  get name () {
    return 'background'
  }

  get schema () {
    return {
      attrs: {
        color: {},
      },

      parseDOM: [
        {
          style: 'background-color',
          getAttrs: color => ({ color }),
        },
      ],

      toDOM: node => [
        'span',
        { style: `background-color: ${node.attrs.color}` },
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


This file contains 38 lines of javascript code.

## Detailed Analysis

**Exports**: Background

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

