# C3Select.vue

## File Metadata
- **Path**: `lib/vue/src/components/c3/Controls/C3Select.vue`
- **Size**: 446 bytes
- **Language**: vue
- **Lines**: 30

## Source Code

```vue
<template>
  <b-form-group
    :label="label"
  >
    <b-form-select
      :value="value"
      :options="options"
      @input="$emit('update', $event)"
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
      default: () => undefined,
    },
    options: {
      default: () => [],
      type: Array,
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

