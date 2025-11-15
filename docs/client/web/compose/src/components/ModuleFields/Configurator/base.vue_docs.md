# base.vue

## File Metadata
- **Path**: `client/web/compose/src/components/ModuleFields/Configurator/base.vue`
- **Size**: 724 bytes
- **Language**: vue
- **Lines**: 47

## Source Code

```vue
<script>
import { compose, NoID } from '@cortezaproject/corteza-js'

export default {
  props: {
    namespace: {
      type: compose.Namespace,
      required: true,
    },

    module: {
      type: compose.Module,
      required: true,
    },

    field: {
      type: compose.ModuleField,
      required: true,
    },

    hasRecords: {
      type: Boolean,
      default: false,
    },
  },

  computed: {
    f: {
      get () {
        return this.field
      },

      set (f) {
        this.$emit('update:field', f)
      },
    },

    isNew () {
      return this.module.moduleID === NoID || this.field.fieldID === NoID
    },

    hasData () {
      return !this.isNew && this.hasRecords
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 47 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

