# Prompt.vue

## File Metadata
- **Path**: `client/web/workflow/src/components/Configurator/Prompt.vue`
- **Size**: 267 bytes
- **Language**: vue
- **Lines**: 14

## Source Code

```vue
<script>
import Function from './Function'
import { components } from '@cortezaproject/corteza-vue'

export default {
  extends: Function,

  methods: {
    async getFunctionTypes () {
      this.functions = components.promptDefinitions || []
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 14 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

