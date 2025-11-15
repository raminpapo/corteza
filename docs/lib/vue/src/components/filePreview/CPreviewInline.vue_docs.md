# CPreviewInline.vue

## File Metadata
- **Path**: `lib/vue/src/components/filePreview/CPreviewInline.vue`
- **Size**: 476 bytes
- **Language**: vue
- **Lines**: 28

## Source Code

```vue
<template>
  <div class="inline h-100">
    <main class="h-100">
      <component
        :is="previewType"
        v-bind="$attrs"
        :max-pages="1"
        :inline="inline"
        :initial-scale="1.5"
        v-on="$listeners"
      />
    </main>
  </div>
</template>

<script lang="js">
import { InlineIMG as IMG, PDF } from './common/types'
import base from './common/base.vue'

export default {
  components: {
    IMG,
    PDF,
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

