# C3Input.vue

## File Metadata
- **Path**: `lib/vue/src/components/c3/Controls/C3Input.vue`
- **Size**: 348 bytes
- **Language**: vue
- **Lines**: 25

## Source Code

```vue
<template>
  <b-form-group
    :label="label"
  >
    <b-form-input
      :value="value"
      @update="$emit('update', $event)"
    />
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
      type: String,
      default: () => '',
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 25 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

