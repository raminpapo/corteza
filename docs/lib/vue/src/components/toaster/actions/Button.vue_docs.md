# Button.vue

## File Metadata
- **Path**: `lib/vue/src/components/toaster/actions/Button.vue`
- **Size**: 228 bytes
- **Language**: vue
- **Lines**: 16

## Source Code

```vue
<template>
  <b-button
    v-bind="options"
    @click="$emit('action')"
  >
    <span v-html="label" />
  </b-button>
</template>

<script lang="js">
import base from './base.vue'

export default {
  extends: base,
}
</script>

```



## Overview

This is a vue file.

This file contains 16 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

