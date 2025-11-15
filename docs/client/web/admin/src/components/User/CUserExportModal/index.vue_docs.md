# index.vue

## File Metadata
- **Path**: `client/web/admin/src/components/User/CUserExportModal/index.vue`
- **Size**: 1,700 bytes
- **Language**: vue
- **Lines**: 94

## Source Code

```vue
<template>
  <div class="d-flex">
    <b-button
      data-test-id="button-export"
      variant="light"
      size="lg"
      class="flex-fill"
      @click="showModal=true"
    >
      {{ $t('export.buttonLabel') }}
    </b-button>

    <b-modal
      :visible="showModal"
      size="lg"
      :title="$t('export.title')"
      hide-footer
      centered
      @hide="onModalHide"
    >
      <keep-alive>
        <component
          :is="stepComponent"
          v-if="!processing"
          v-bind="$props"
          :session="session"
          @configured="onConfigured"
          @close="onClose"
          v-on="$listeners"
        />
        <div
          v-else
          class="p-5 h-100 d-flex align-items-center justify-content-center"
        >
          <b-spinner />
        </div>
      </keep-alive>
    </b-modal>
  </div>
</template>

<script>
import ExportConfiguration from './ExportConfiguration.vue'

export default {
  i18nOptions: {
    namespaces: 'system.users',
  },

  name: 'CUserExport',

  data () {
    return {
      step: 0,
      showModal: false,
      session: {},
      components: [ExportConfiguration],

      processing: false,
    }
  },

  computed: {
    stepComponent () {
      return this.components[this.step]
    },
  },

  methods: {
    onModalHide () {
      this.step = 0
      this.session = {}
      this.showModal = false
    },

    async onConfigured (e) {
      this.processing = true
      this.$emit('export', e)
      this.onReset()
      this.onClose()
      this.processing = false
    },

    onReset () {
      this.step = 0
      this.$emit('reset')
    },

    onClose () {
      this.showModal = false
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 94 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

