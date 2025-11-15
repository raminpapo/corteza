# FileUpload.vue

## File Metadata
- **Path**: `client/web/compose/src/components/Namespaces/Importer/FileUpload.vue`
- **Size**: 938 bytes
- **Language**: vue
- **Lines**: 56

## Source Code

```vue
<template>
  <b-card>
    <uploader
      class="uploader"
      :label="$t('import.uploadFilePlaceholder')"
      :endpoint="endpoint"
      :accepted-files="['application/zip']"
      @uploaded="onUploaded"
    />
  </b-card>
</template>

<script>
import Uploader from 'corteza-webapp-compose/src/components/Public/Page/Attachment/Uploader'

export default {
  i18nOptions: {
    namespaces: 'namespace',
  },

  components: {
    Uploader,
  },

  data () {
    return {
      session: null,
      sessionFile: null,
    }
  },

  computed: {
    endpoint () {
      return this.$ComposeAPI.namespaceImportInitEndpoint({})
    },

    canContinue () {
      return !!this.session
    },
  },

  methods: {
    onUploaded (e, f) {
      this.session = e
      this.sessionFile = f
      this.fileUploaded()
    },

    fileUploaded () {
      this.$emit('fileUploaded', {
        ...this.session || {},
      })
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 56 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

