# CUploaderWithPreview.vue

## File Metadata
- **Path**: `client/web/admin/src/components/CUploaderWithPreview.vue`
- **Size**: 1,103 bytes
- **Language**: vue
- **Lines**: 72

## Source Code

```vue
<template>
  <b-form
    @submit.prevent="$emit('upload')"
  >
    <div
      v-if="value"
      class="d-flex justify-content-center w-100 mb-2"
    >
      <b-img
        :src="value"
        class="mw-100 h-auto"
      />
    </div>

    <c-uploader
      v-if="!disabled"
      :endpoint="endpoint"
      :labels="labels"
      :accepted-files="['image/*']"
      @upload="$emit('upload', $event)"
    />
  </b-form>
</template>

<script>
import CUploader from 'corteza-webapp-admin/src/components/CUploader'

export default {
  name: 'CUploaderWithPreview',

  components: {
    CUploader,
  },

  props: {
    value: {
      type: String,
      default: () => undefined,
    },

    disabled: {
      type: Boolean,
      default: () => false,
    },

    labels: {
      type: Object,
      default: () => ({}),
    },

    endpoint: {
      type: String,
      required: true,
    },
    acceptedFiles: {
      type: Array,
      default: () => [],
    },

    maxFilesize: {
      type: Number,
      default: 100,
    },
  },

  data () {
    return {
      panels: [],
    }
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 72 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

