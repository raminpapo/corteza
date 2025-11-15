# errors.vue

## File Metadata
- **Path**: `client/web/compose/src/components/ModuleFields/errors.vue`
- **Size**: 889 bytes
- **Language**: vue
- **Lines**: 45

## Source Code

```vue
<template>
  <div>
    <b-form-invalid-feedback
      v-for="(error, i) in set"
      :key="i"
      force-show
      class="m-0"
    >
      <span
        :class="{ 'text-primary': error.kind.includes('warning') }"
      >
        {{ $t(error.message, { interpolation: { escapeValue: false }, value: error.meta.value}) }}
      </span>
    </b-form-invalid-feedback>
  </div>
</template>
<script>
import { validator } from '@cortezaproject/corteza-js'

export default {
  i18nOptions: {
    namespaces: 'field',
  },

  props: {
    errors: {
      type: validator.Validated,
      required: true,
      default: undefined,
    },

    index: {
      type: Number,
      required: false,
      default: -1,
    },
  },

  computed: {
    set () {
      return (this.index >= 0 ? this.errors.filterByMeta('index', this.index).get() : this.errors.get()).slice(0, 1)
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 45 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

