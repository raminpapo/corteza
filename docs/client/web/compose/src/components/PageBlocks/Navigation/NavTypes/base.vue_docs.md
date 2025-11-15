# base.vue

## File Metadata
- **Path**: `client/web/compose/src/components/PageBlocks/Navigation/NavTypes/base.vue`
- **Size**: 329 bytes
- **Language**: vue
- **Lines**: 25

## Source Code

```vue
<script>
export default {
  i18nOptions: {
    namespaces: 'block',
  },

  props: {
    item: {
      type: Object,
      required: true,
    },
  },

  computed: {
    options: {
      get () {
        return this.item.options
      },
      set (options) {
        this.item.options = options
      },
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 25 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

