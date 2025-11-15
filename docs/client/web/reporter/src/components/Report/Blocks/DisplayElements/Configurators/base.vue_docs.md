# base.vue

## File Metadata
- **Path**: `client/web/reporter/src/components/Report/Blocks/DisplayElements/Configurators/base.vue`
- **Size**: 491 bytes
- **Language**: vue
- **Lines**: 32

## Source Code

```vue
<script>
export default {
  props: {
    displayElementOptions: {
      type: Object,
      default: () => ({}),
    },

    columns: {
      type: Array,
      required: true,
    },

    datasource: {
      type: Object,
      default: undefined,
    },
  },

  computed: {
    options: {
      get () {
        return this.displayElementOptions || undefined
      },

      set (options = {}) {
        this.$emit('update:displayElementOptions', options)
      },
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 32 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

