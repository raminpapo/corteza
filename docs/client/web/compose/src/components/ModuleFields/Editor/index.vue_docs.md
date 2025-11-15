# index.vue

## File Metadata
- **Path**: `client/web/compose/src/components/ModuleFields/Editor/index.vue`
- **Size**: 881 bytes
- **Language**: vue
- **Lines**: 44

## Source Code

```vue
<script>
import base from './base'
import * as Editors from './loader'

export default {
  i18nOptions: {
    namespaces: 'notification',
  },

  components: {
    ...Editors,
  },

  extends: base,

  computed: {
    component () {
      const kind = this.field.kind.toLocaleLowerCase()
      const keys = Object.keys(this.$options.components)
      const i = keys.map(c => c.toLocaleLowerCase()).findIndex(c => c === kind)

      if (i >= 0) {
        return Editors[keys[i]]
      } else {
        return null
      }
    },
  },

  render (createElement) {
    const cmp = this.component

    if (cmp) {
      return createElement(cmp, {
        props: this.$props,
        on: this.$listeners,
        scopedSlots: this.$scopedSlots,
      })
    } else {
      return createElement('code', this.$t('field.unknownFieldKind', { kind: this.field.kind }))
    }
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 44 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

