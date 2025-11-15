# Dropdown.vue

## File Metadata
- **Path**: `lib/vue/src/components/toaster/actions/Dropdown.vue`
- **Size**: 559 bytes
- **Language**: vue
- **Lines**: 32

## Source Code

```vue
<template>
  <b-dropdown v-bind="options">
    <template v-slot:button-content>
      <span v-html="label" />
    </template>

    <component
      :is="fromKind(opt)"
      v-for="(opt, i) in options.items || []"
      :key="i"
      v-bind="opt"
      @click="$emit('action', opt.value)"
    >
      <span v-html="opt.label" />
    </component>
  </b-dropdown>
</template>

<script lang="js">
import base from './base.vue'

export default {
  extends: base,

  methods: {
    fromKind ({ kind }) {
      return `b-dropdown-${kind}`
    },
  },
}

</script>

```



## Overview

This is a vue file.

This file contains 32 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

