# File.vue

## File Metadata
- **Path**: `client/web/compose/src/components/ModuleFields/Viewer/File.vue`
- **Size**: 653 bytes
- **Language**: vue
- **Lines**: 36

## Source Code

```vue
<template>
  <div
    style="min-width: fit-content;"
    @click.stop
  >
    <list-loader
      kind="record"
      :set="set"
      :namespace="namespace"
      :mode="field.options.mode"
      :hide-file-name="field.options.hideFileName"
      :preview-options="options"
    />

    <errors :errors="errors" />
  </div>
</template>

<script>
import base from './base'
import ListLoader from 'corteza-webapp-compose/src/components/Public/Page/Attachment/ListLoader'

export default {
  components: {
    ListLoader,
  },

  extends: base,

  computed: {
    set () {
      return this.field.isMulti ? this.value : [this.value]
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 36 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

