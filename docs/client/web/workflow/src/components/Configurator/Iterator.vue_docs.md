# Iterator.vue

## File Metadata
- **Path**: `client/web/workflow/src/components/Configurator/Iterator.vue`
- **Size**: 462 bytes
- **Language**: vue
- **Lines**: 17

## Source Code

```vue
<script>
import Function from './Function'

export default {
  extends: Function,

  methods: {
    async getFunctionTypes () {
      return this.$AutomationAPI.functionList()
        .then(({ set }) => {
          this.functions = set.filter(({ kind = '' }) => kind === 'iterator').sort((a, b) => a.meta.short.localeCompare(b.meta.short))
        })
        .catch(this.toastErrorHandler(this.$t('notification:failed-fetch-functions')))
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 17 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

