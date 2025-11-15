# CHint.vue

## File Metadata
- **Path**: `lib/vue/src/components/hint/CHint.vue`
- **Size**: 642 bytes
- **Language**: vue
- **Lines**: 39

## Source Code

```vue
<template>
  <div
    v-if="tooltip"
    v-b-tooltip.noninteractive.hover.right="{ variant: tooltipVariant, title: tooltip, container: '#body' }"
    class="d-flex align-items-center ml-1"
  >
    <font-awesome-icon
      :icon="icon"
      :class="iconClass"
    />
  </div>
</template>

<script>

export default {
  props: {
    icon: {
      type: Array,
      default: () => ['far', 'question-circle'],
    },

    iconClass: {
      type: String,
      default: 'text-primary',
    },

    tooltip: {
      type: String,
      default: '',
    },

    tooltipVariant: {
      type: String,
      default: 'dark',
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 39 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

