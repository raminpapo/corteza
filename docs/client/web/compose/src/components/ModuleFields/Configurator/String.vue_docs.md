# String.vue

## File Metadata
- **Path**: `client/web/compose/src/components/ModuleFields/Configurator/String.vue`
- **Size**: 409 bytes
- **Language**: vue
- **Lines**: 23

## Source Code

```vue
<template>
  <div>
    <b-form-checkbox v-model="f.options.multiLine">
      {{ $t('kind.string.multiLine') }}
    </b-form-checkbox>

    <b-form-checkbox v-model="f.options.useRichTextEditor">
      {{ $t('kind.string.richText') }}
    </b-form-checkbox>
  </div>
</template>

<script>
import base from './base'

export default {
  i18nOptions: {
    namespaces: 'field',
  },

  extends: base,
}
</script>

```



## Overview

This is a vue file.

This file contains 23 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

