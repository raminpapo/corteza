# base.vue

## File Metadata
- **Path**: `lib/vue/src/components/prompts/kinds/base.vue`
- **Size**: 719 bytes
- **Language**: vue
- **Lines**: 40

## Source Code

```vue
<script lang="js">
import { pVal, pType } from '../utils.ts'

export default {
  props: {
    loading: {
      type: Boolean,
      default: () => false,
    },

    payload: {
      type: Object,
    },
  },

  computed: {
    message () {
      return this.pVal('message', '')
    },
  },

  methods: {
    pVal (k, def = undefined) {
      return pVal(this.payload, k, def)
    },

    pType (k, def = undefined) {
      return pType(this.payload, k, def)
    },

    pRaw (k, defValue = undefined, defType = undefined) {
      if (this.payload && this.payload[k] && this.payload[k] !== undefined) {
        return this.payload[k]
      }

      return { '@type': defType, '@value': defValue}
    }
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 40 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

