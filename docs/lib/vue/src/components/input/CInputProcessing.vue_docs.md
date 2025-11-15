# CInputProcessing.vue

## File Metadata
- **Path**: `lib/vue/src/components/input/CInputProcessing.vue`
- **Size**: 661 bytes
- **Language**: vue
- **Lines**: 40

## Source Code

```vue
<template>
  <b-button
    :variant="variant"
    :disabled="disabled || processing"
    :size="size"
    v-on="$listeners"
    class="d-inline-flex align-items-center justify-content-center"
  >
    <slot />
    <b-spinner
      v-if="processing"
      :processing="processing"
      small
      class="ml-1"
    />
  </b-button>
</template>

<script>
export default {
  props: {
    variant: {
      type: String,
      default: "primary",
    },
    size: {
      type: String,
      default: "md",
    },
    processing: {
      type: Boolean,
      default: false,
    },
    disabled: {
      type: Boolean,
      default: false,
    },
  },
};
</script>

```



## Overview

This is a vue file.

This file contains 40 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

