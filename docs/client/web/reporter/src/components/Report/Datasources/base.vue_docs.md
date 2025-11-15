# base.vue

## File Metadata
- **Path**: `client/web/reporter/src/components/Report/Datasources/base.vue`
- **Size**: 740 bytes
- **Language**: vue
- **Lines**: 42

## Source Code

```vue
<script>
export default {
  props: {
    index: {
      type: Number,
      required: true,
    },

    step: {
      type: Object,
      required: true,
      default: () => ({}),
    },

    datasources: {
      type: Array,
      required: false,
      default: () => [],
    },

    creating: {
      type: Boolean,
      default: true,
    },
  },

  computed: {
    kind () {
      return Object.keys(this.step)
    },

    nameState () {
      const name = this.step[this.kind].name
      const isDuplicate = this.datasources.some(({ step }, index) => {
        return index !== this.index && step[Object.keys(step)].name === name && name
      })

      return name.length > 0 && !isDuplicate ? null : false
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 42 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

