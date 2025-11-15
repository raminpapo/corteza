# base.vue

## File Metadata
- **Path**: `lib/vue/src/components/filePreview/common/types/base.vue`
- **Size**: 616 bytes
- **Language**: vue
- **Lines**: 46

## Source Code

```vue
<script lang="js">
export default {
  props: {
    labels: {
      type: Object,
      default: () => ({}),
    },

    src: {
      required: true,
      type: [ String, Object ],
      default: undefined,
    },

    mime: {
      type: String,
      default: undefined,
    },

    meta: {
      type: Object,
      default: () => ({}),
    },

    name: {
      type: String,
      default: null,
    },

    previewStyle: {
      type: Object,
      default: () => ({}),
    },

    previewClass: {
      type: Array,
      default: () => [],
    },

    inline: {
      type: Boolean,
    },
  },
}

</script>

```



## Overview

This is a vue file.

This file contains 46 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

