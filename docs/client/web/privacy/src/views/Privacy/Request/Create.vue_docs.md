# Create.vue

## File Metadata
- **Path**: `client/web/privacy/src/views/Privacy/Request/Create.vue`
- **Size**: 1,065 bytes
- **Language**: vue
- **Lines**: 58

## Source Code

```vue
<template>
  <b-container
    class="d-flex flex-column p-3"
  >
    <request-editor
      v-if="kind"
      :kind="kind"
      @submit="onSubmit"
    />
  </b-container>
</template>

<script>
import RequestEditor from 'corteza-webapp-privacy/src/components/Requests/Editor'

export default {
  name: 'RequestView',

  i18nOptions: {
    namespaces: 'request',
    keyPrefix: 'create',
  },

  components: {
    RequestEditor,
  },

  props: {
    kind: {
      type: String,
      required: true,
    },
  },

  data () {
    return {
      processing: false,
    }
  },

  methods: {
    onSubmit ({ kind, payload }) {
      this.processing = true

      payload = [payload]

      return this.$SystemAPI.dataPrivacyRequestCreate({ kind, payload })
        .then(({ requestID, kind } = {}) => {
          this.$router.push({ name: 'request.view', params: { requestID, kind } })
        })
        .catch(this.toastErrorHandler(this.$t('notification:list.load.error')))
        .finally(() => {
          this.processing = false
        })
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 58 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

