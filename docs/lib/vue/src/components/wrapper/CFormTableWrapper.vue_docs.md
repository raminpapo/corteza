# CFormTableWrapper.vue

## File Metadata
- **Path**: `lib/vue/src/components/wrapper/CFormTableWrapper.vue`
- **Size**: 995 bytes
- **Language**: vue
- **Lines**: 61

## Source Code

```vue
<template>
  <div class="list-background w-100 p-3 rounded border border-light">
    <slot></slot>

    <b-button
      v-if="!hideAddButton"
      variant="primary"
      size="sm"
      :data-test-id="testID"
      :class="addButtonClass"
      :disabled="disableAddButton"
      @click="$emit('add-item')"
    >
       <font-awesome-icon
         :icon="['fas', 'plus']"
         class="mr-1"
       />

      {{ labels.addButton || '' }}
    </b-button>
  </div>
</template>

<script>
export default {
  name: 'CFormTableWrapper',

  props: {
    labels: {
      type: Object,
      default: () => {},
    },

    hideAddButton: {
      type: Boolean,
      default: false,
    },

    disableAddButton: {
      type: Boolean,
      default: false,
    },

    addButtonClass: {
      type: String,
      default: '',
    },

    buttonTestId : {
      type: String,
      default: '',
    }
  },
}
</script>

<style scoped>
.list-background {
  background-color: var(--body-bg);
}
</style>

```



## Overview

This is a vue file.

This file contains 61 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

