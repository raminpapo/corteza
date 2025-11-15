# CInputCron.vue

## File Metadata
- **Path**: `lib/vue/src/components/input/CInputCron.vue`
- **Size**: 374 bytes
- **Language**: vue
- **Lines**: 30

## Source Code

```vue
<template>

</template>
<script lang="js">
export default {
  props: {
    value: {
      type: String,
      required: true,
    },

    simple: {
      type: Boolean,
      default: false,
    },
  },

  computed: {
    cronValue: {
      get () {
        return this.value
      },

      set (value) {
        this.$emit('input', value)
      },
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 30 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

