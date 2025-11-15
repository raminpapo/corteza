# base.vue

## File Metadata
- **Path**: `lib/vue/src/components/filePreview/common/base.vue`
- **Size**: 456 bytes
- **Language**: vue
- **Lines**: 23

## Source Code

```vue
<script lang="js">
import { getComponent } from './index.js'

export default {
  inheritAttrs: false,

  props: {
    inline: {
      type: Boolean,
    },
  },

  computed: {
    previewType () {
      const component = getComponent({ type: this.$attrs.mime, src: this.$attrs.src, name: this.$attrs.name })
      if (!component) {
        this.$emit('previewUnavailable', { type: this.$attrs.mime })
      }
      return component
    },
  },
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

