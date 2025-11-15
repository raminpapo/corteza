# Pagination.vue

## File Metadata
- **Path**: `client/web/compose/src/components/ModuleFields/Common/Pagination.vue`
- **Size**: 694 bytes
- **Language**: vue
- **Lines**: 42

## Source Code

```vue
<template>
  <li
    class="d-flex mt-1 mx-1"
  >
    <b-button
      class="flex-grow-1"
      :disabled="!hasPrevPage"
      size="sm"
      @click="$emit('prev')"
    >
      <font-awesome-icon
        :icon="['fas', 'chevron-left']"
      />
    </b-button>
    <b-button
      class="flex-grow-1 ml-1"
      :disabled="!hasNextPage"
      size="sm"
      @click="$emit('next')"
    >
      <font-awesome-icon
        :icon="['fas', 'chevron-right']"
      />
    </b-button>
  </li>
</template>

<script>
export default {
  props: {
    hasPrevPage: {
      type: Boolean,
      required: true,
    },

    hasNextPage: {
      type: Boolean,
      required: true,
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 42 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

