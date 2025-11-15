# CTranslatorButton.c3.js

## File Metadata
- **Path**: `client/web/compose/src/components/Translator/CTranslatorButton.c3.js`
- **Size**: 408 bytes
- **Language**: javascript
- **Lines**: 19

## Source Code

```javascript
import component from './CTranslatorButton.vue'
import { components } from '@cortezaproject/corteza-vue'
const { input } = components.C3.controls

const props = {
  buttonClass: 'p-0 m-0',
  buttonVariant: 'link',
}

export default {
  name: 'Button',
  group: ['Translator'],
  component,
  props,
  controls: [
    input('Button class', 'buttonClass'),
    input('Button variant', 'buttonVariant'),
  ],
}

```



## Overview

This is a javascript file.

This file contains 19 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

