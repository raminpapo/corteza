# Composer.vue

## File Metadata
- **Path**: `client/web/compose/src/components/PageBlocks/Nylas/Components/Composer.vue`
- **Size**: 633 bytes
- **Language**: vue
- **Lines**: 39

## Source Code

```vue
<template>
  <nylas-composer
    :id="componentID"
    ref="composer"
    :access_token="accessToken"
    theme="light"
    show_header="false"
  />
</template>

<script>
import base from './base'
import '@nylas/components-composer'

export default {
  extends: base,

  props: {
    prefillValues: {
      type: Object,
      default: () => ({}),
    },
  },

  watch: {
    prefillValues: {
      deep: true,
      immediate: true,
      handler (value) {
        this.$nextTick(() => {
          const el = this.$refs.composer
          // Set initial Values
          el.value = value
        })
      },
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

