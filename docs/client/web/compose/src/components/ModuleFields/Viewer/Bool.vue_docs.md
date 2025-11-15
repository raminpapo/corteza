# Bool.vue

## File Metadata
- **Path**: `client/web/compose/src/components/ModuleFields/Viewer/Bool.vue`
- **Size**: 398 bytes
- **Language**: vue
- **Lines**: 21

## Source Code

```vue
<script>
import base from './base'

export default {
  extends: base,

  computed: {
    formatted () {
      const { trueLabel, falseLabel } = this.field.options

      if (this.value === '1') {
        return trueLabel || this.$t('general:label.yes')
      } else if (this.value === '0') {
        return falseLabel || this.$t('general:label.no')
      }

      return ''
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 21 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

