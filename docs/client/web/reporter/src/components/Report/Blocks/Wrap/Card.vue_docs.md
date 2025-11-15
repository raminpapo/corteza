# Card.vue

## File Metadata
- **Path**: `client/web/reporter/src/components/Report/Blocks/Wrap/Card.vue`
- **Size**: 572 bytes
- **Language**: vue
- **Lines**: 33

## Source Code

```vue
<template>
  <div class="h-100 p-2 overflow-hidden">
    <b-card
      no-body
      class="h-100 border-0 shadow-sm overflow-hidden"
    >
      <b-card-header class="sticky-top border-0 p-0">
        <slot
          name="header"
        />
      </b-card-header>

      <b-card-body
        v-if="bodySet"
        class="p-0 h-100"
      >
        <slot
          name="default"
        />
      </b-card-body>
    </b-card>
  </div>
</template>

<script>
export default {
  computed: {
    bodySet () {
      return !!this.$scopedSlots.default
    },
  },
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

