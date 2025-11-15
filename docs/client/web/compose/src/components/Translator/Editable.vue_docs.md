# Editable.vue

## File Metadata
- **Path**: `client/web/compose/src/components/Translator/Editable.vue`
- **Size**: 934 bytes
- **Language**: vue
- **Lines**: 51

## Source Code

```vue
<template>
  <div
    v-once
    class="m-1 p-2 text-break"
    contenteditable="true"
    :value="value"
    :placeholder="placeholder"
    @input="$emit('input', $event.target.innerHTML)"
    v-text="value"
  />
</template>
<script lang="js">
export default {
  // inspired by:
  // https://forum.vuejs.org/t/v-html-prevent-dom-refresh/3125/5
  props: {
    value: {
      type: String,
      required: true,
    },
    placeholder: {
      type: String,
      default: '',
    },
  },
  watch: {
    value (newValue) {
      if (document.activeElement === this.$el) {
        return
      }

      const s = document.createElement('div')
      s.innerHTML = newValue

      this.$el.innerText = s.innerText
    },
  },
}
</script>
<style lang="scss" scoped>
div {
  cursor: text;
}

div:empty::before {
  content: attr(placeholder);
  color: var(--secondary);
  pointer-events: none;
  display: block; /* For Firefox */
}
</style>

```



## Overview

This is a vue file.

This file contains 51 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

