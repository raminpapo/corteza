# DateTime.vue

## File Metadata
- **Path**: `client/web/compose/src/components/ModuleFields/Viewer/DateTime.vue`
- **Size**: 351 bytes
- **Language**: vue
- **Lines**: 15

## Source Code

```vue
<script>
import base from './base'

export default {
  extends: base,
  computed: {
    formatted () {
      if (this.field.isMulti && this.value) {
        return this.value.map(v => this.field.formatValue(v)).join(this.field.options.multiDelimiter)
      }
      return this.value ? this.field.formatValue(this.value) : null
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 15 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

