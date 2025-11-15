# CContentHeader.vue

## File Metadata
- **Path**: `client/web/admin/src/components/CContentHeader.vue`
- **Size**: 359 bytes
- **Language**: vue
- **Lines**: 24

## Source Code

```vue
<template>
  <div
    class="d-flex justify-content-end flex-wrap gap-1 mb-2 flex-fill-child"
  >
    <portal to="topbar-title">
      {{ title }}
    </portal>
    <slot />
  </div>
</template>

<script>
export default {
  name: 'CContentHeader',

  props: {
    title: {
      type: String,
      required: false,
      default: '',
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

