# CPromptNotification.vue

## File Metadata
- **Path**: `lib/vue/src/components/prompts/kinds/CPromptNotification.vue`
- **Size**: 414 bytes
- **Language**: vue
- **Lines**: 22

## Source Code

```vue
<template>
  <div>
    <p
      v-html="message"
      class="mb-0"
    />
  </div>
</template>
<script lang="js">
import base from './base.vue'

export default {
  extends: base,
  name: 'c-prompt-notification',

    mounted () {
    // Non blocking, return to workflow right away
    // keep indicates if toast will be kept open until auto delay hides it
    this.$emit('submit', { keep: true })
  }
}
</script>

```



## Overview

This is a vue file.

This file contains 22 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

