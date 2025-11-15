# CCorredorManualButtons.vue

## File Metadata
- **Path**: `lib/vue/src/components/corredor/CCorredorManualButtons.vue`
- **Size**: 869 bytes
- **Language**: vue
- **Lines**: 55

## Source Code

```vue
<template>
  <b-button-group
    v-if="buttons.length"
    :size="size"
  >
    <b-button
      v-for="(b, i) in buttons"
      :key="i"
      :variant="b.variant || defaultVariant"
      :class="buttonClass"
      @click="$emit('click', b)"
    >
      {{ b.label }}
    </b-button>
  </b-button-group>
</template>

<script lang="js">
export default {
  props: {
    resourceType: {},

    uiSlot: {
      type: String,
      required: true,
    },

    uiPage: {
      type: String,
      required: true,
    },

    defaultVariant: {
      type: String,
      default: () => 'link'
    },

    buttonClass: {
      type: String,
      default: () => 'mr-1'
    },

    size: {
      type: String,
      default: () => 'md'
    },
  },

  computed: {
    buttons () {
      return this.$UIHooks.Find(this.resourceType, this.uiPage, this.uiSlot)
    }
  }
}
</script>

```



## Overview

This is a vue file.

This file contains 55 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

