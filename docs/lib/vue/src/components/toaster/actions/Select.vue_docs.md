# Select.vue

## File Metadata
- **Path**: `lib/vue/src/components/toaster/actions/Select.vue`
- **Size**: 536 bytes
- **Language**: vue
- **Lines**: 33

## Source Code

```vue
<template>
  <b-form-select
    v-bind="options"
    :value="null"
    class="w-auto"
    @change="$emit('action', $event)"
  >
    <template v-slot:first>
      <option
        :value="null"
        disabled
        v-html="label"
      />
    </template>

    <option
      v-for="(opt, i) in options.items || []"
      :key="i"
      v-bind="opt"
      :value="opt.value"
      v-html="opt.label"
    />
  </b-form-select>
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

This file contains 33 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

