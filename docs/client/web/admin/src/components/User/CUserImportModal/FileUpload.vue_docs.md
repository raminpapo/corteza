# FileUpload.vue

## File Metadata
- **Path**: `client/web/admin/src/components/User/CUserImportModal/FileUpload.vue`
- **Size**: 786 bytes
- **Language**: vue
- **Lines**: 51

## Source Code

```vue
<template>
  <div>
    <c-uploader
      :labels="{
        instructions: $t('import.uploadFilePlaceholder'),
      }"
      :endpoint="endpoint"
      :accepted-files="['application/zip']"
      @upload="onUploaded"
    />
  </div>
</template>

<script>
import CUploader from 'corteza-webapp-admin/src/components/CUploader'

export default {
  i18nOptions: {
    namespaces: 'system.users',
  },

  name: 'CFileUpload',

  components: {
    CUploader,
  },

  data () {
    return {
      session: null,
      sessionFile: null,
    }
  },

  computed: {
    endpoint () {
      return this.$SystemAPI.userImportEndpoint({})
    },

    canContinue () {
      return !!this.session
    },
  },

  methods: {
    onUploaded () {
      this.$emit('imported', {})
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 51 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

