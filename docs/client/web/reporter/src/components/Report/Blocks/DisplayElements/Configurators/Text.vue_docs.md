# Text.vue

## File Metadata
- **Path**: `client/web/reporter/src/components/Report/Blocks/DisplayElements/Configurators/Text.vue`
- **Size**: 571 bytes
- **Language**: vue
- **Lines**: 31

## Source Code

```vue
<template>
  <b-form-group>
    <c-rich-text-input
      v-if="options"
      v-model="options.value"
      :labels="{
        urlPlaceholder: $t('label.urlPlaceholder'),
        ok: $t('label.ok'),
        openLinkInNewTab: $t('label.openLinkInNewTab'),
      }"
    />
  </b-form-group>
</template>

<script>
import base from './base'
import { components } from '@cortezaproject/corteza-vue'
const { CRichTextInput } = components

export default {
  i18nOptions: {
    namespaces: 'general',
  },

  components: {
    CRichTextInput,
  },

  extends: base,
}
</script>

```



## Overview

This is a vue file.

This file contains 31 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

