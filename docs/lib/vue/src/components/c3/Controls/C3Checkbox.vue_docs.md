# C3Checkbox.vue

## File Metadata
- **Path**: `lib/vue/src/components/c3/Controls/C3Checkbox.vue`
- **Size**: 374 bytes
- **Language**: vue
- **Lines**: 24

## Source Code

```vue
<template>
  <b-form-group>
    <b-form-checkbox
      :checked="value"
      @change="$emit('update', $event)"
    >
      {{ label }}
    </b-form-checkbox>
  </b-form-group>
</template>
<script>
export default {
  props: {
    label: {
      required: true,
      type: String,
    },
    value: {
      type: Boolean,
      default: () => false,
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 24 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

