# Index.vue

## File Metadata
- **Path**: `client/web/compose/src/views/Admin/Index.vue`
- **Size**: 808 bytes
- **Language**: vue
- **Lines**: 46

## Source Code

```vue
<template>
  <div
    v-if="namespace.canManageNamespace"
    class="d-flex flex-column w-100 h-100"
  >
    <router-view
      class="flex-grow-1 overflow-auto"
      :namespace="namespace"
    />

    <portal-target
      name="admin-toolbar"
    />
  </div>
</template>

<script>
export default {
  name: 'AdminRoot',

  props: {
    namespace: {
      type: Object,
      required: false,
      default: undefined,
    },
  },

  watch: {
    '$route.name': {
      immediate: true,
      handler (name, oldName) {
        if (!oldName || oldName === 'admin.pages.builder') {
          document.title = this.$t('general:label.app-name.private')
        }
      },
    },
  },

  mounted () {
    if (!this.namespace.canManageNamespace) {
      this.$router.push({ name: 'pages' })
    }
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

