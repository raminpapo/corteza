# FileBase.vue

## File Metadata
- **Path**: `client/web/compose/src/components/PageBlocks/FileBase.vue`
- **Size**: 502 bytes
- **Language**: vue
- **Lines**: 28

## Source Code

```vue
<template>
  <wrap
    v-bind="$props"
    v-on="$listeners"
  >
    <list-loader
      kind="page"
      :set="options.attachments"
      :namespace="namespace"
      :mode="options.mode"
      :hide-file-name="options.hideFileName"
      :preview-options="options"
      class="h-100 p-2"
    />
  </wrap>
</template>
<script>
import base from './base'
import ListLoader from '../Public/Page/Attachment/ListLoader'

export default {
  components: {
    ListLoader,
  },

  extends: base,
}
</script>

```



## Overview

This is a vue file.

This file contains 28 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

