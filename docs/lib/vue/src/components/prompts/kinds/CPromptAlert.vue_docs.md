# CPromptAlert.vue

## File Metadata
- **Path**: `lib/vue/src/components/prompts/kinds/CPromptAlert.vue`
- **Size**: 517 bytes
- **Language**: vue
- **Lines**: 23

## Source Code

```vue
<template>
  <div>
    <p v-if="!!message" v-html="message" />

    <div class="d-flex justify-content-end gap-1">
      <b-button
        @click="$emit('submit', { confirmed: pRaw('buttonValue', true, 'Boolean') })"
        :variant="pVal('buttonVariant', 'primary')"
        :disabled="loading"
      >
        {{ pVal('buttonLabel', 'OK') }}
      </b-button>
    </div>
  </div>
</template>
<script lang="js">
import base from './base.vue'

export default {
  extends: base,
  name: 'c-prompt-alert',
}
</script>

```



## Overview

This is a vue file.

This file contains 23 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

