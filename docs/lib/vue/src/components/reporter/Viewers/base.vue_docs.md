# base.vue

## File Metadata
- **Path**: `lib/vue/src/components/reporter/Viewers/base.vue`
- **Size**: 369 bytes
- **Language**: vue
- **Lines**: 25

## Source Code

```vue
<script>
export default {
  props: {
    displayElement: {
      type: Object,
      required: true,
    },

    labels: {
      type: Object,
      default: () => ({})
    },
  },

  computed: {
    dataframes () {
      return this.displayElement.dataframes || []
    },

    options () {
      return this.displayElement.options || undefined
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

