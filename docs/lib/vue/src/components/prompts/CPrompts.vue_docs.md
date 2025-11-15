# CPrompts.vue

## File Metadata
- **Path**: `lib/vue/src/components/prompts/CPrompts.vue`
- **Size**: 653 bytes
- **Language**: vue
- **Lines**: 35

## Source Code

```vue
<template>
  <div>
    <c-prompt-toast
      :hide-toasts="hideToasts"
    />
    <c-prompt-modal />
  </div>
</template>
<script>
import CPromptToast from './CPromptToast.vue'
import CPromptModal from './CPromptModal.vue'

/**
 * Container for prompt toast and modal
 *
 * Toast serves as a notifier and placeholder for light prompts
 * Modal serves as prompt lister and placeholder all prompt types
 *
 * All communication between the two components go through wf-prompt state
 */
export default {
  name: 'c-prompts',

  components: {
    CPromptToast,
    CPromptModal
  },

  props: {
    hideToasts: {
      type: Boolean,
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 35 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

