# Email.vue

## File Metadata
- **Path**: `client/web/compose/src/components/ModuleFields/Configurator/Email.vue`
- **Size**: 291 bytes
- **Language**: vue
- **Lines**: 19

## Source Code

```vue
<template>
  <div>
    <b-form-checkbox v-model="f.options.outputPlain">
      {{ $t('kind.email.preventToLink') }}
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

This file contains 19 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

