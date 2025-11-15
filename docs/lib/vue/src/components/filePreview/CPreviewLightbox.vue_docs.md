# CPreviewLightbox.vue

## File Metadata
- **Path**: `lib/vue/src/components/filePreview/CPreviewLightbox.vue`
- **Size**: 668 bytes
- **Language**: vue
- **Lines**: 38

## Source Code

```vue
<template>
  <c-lightbox v-on="$listeners">
    <!-- Proxy slots -->
    <template
      v-for="(_, slot) of $scopedSlots"
      v-slot:[slot]="scope"
    >
      <slot
        :name="slot"
        v-bind="scope"
        v-on="$listeners"
      />
    </template>

    <component
      :is="previewType"
      slot="main"
      v-bind="$attrs"
      v-on="$listeners"
    />
  </c-lightbox>
</template>

<script lang="js">
import { LightboxIMG as IMG, PDF } from './common/types'
import { CLightbox } from '../lightbox/index.ts'
import base from './common/base.vue'

export default {
  components: {
    CLightbox,
    IMG,
    PDF,
  },

  extends: base,
}
</script>

```



## Overview

This is a vue file.

This file contains 38 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

