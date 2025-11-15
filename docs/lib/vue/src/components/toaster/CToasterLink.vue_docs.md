# CToasterLink.vue

## File Metadata
- **Path**: `lib/vue/src/components/toaster/CToasterLink.vue`
- **Size**: 248 bytes
- **Language**: vue
- **Lines**: 20

## Source Code

```vue
<template>
  <div>
    <router-link
      :to="link"
    >
      {{ link.label }}
    </router-link>
  </div>
</template>

<script lang="js">
export default {
  props: {
    link: {
      type: Object,
      required: true,
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 20 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

