# IFrameBase.vue

## File Metadata
- **Path**: `client/web/compose/src/components/PageBlocks/IFrameBase.vue`
- **Size**: 1,678 bytes
- **Language**: vue
- **Lines**: 78

## Source Code

```vue
<template>
  <wrap
    v-bind="$props"
    v-on="$listeners"
    @refreshBlock="refresh"
  >
    <iframe
      v-if="src"
      ref="iframe"
      class="h-100 w-100 border-0"
      :src="src | checkValidURL"
    />
  </wrap>
</template>
<script>
import base from './base'
import { NoID } from '@cortezaproject/corteza-js'
import { evaluatePrefilter, isFieldInFilter } from 'corteza-webapp-compose/src/lib/record-filter'

export default {
  extends: base,

  computed: {
    src () {
      const { srcField, src } = this.options
      const blank = 'about:blank'
      let url = src

      if (this.options.srcField) {
        if (this.record) {
          url = this.record.values[srcField]
        }
      }

      const interpolatedURL = evaluatePrefilter(url, {
        record: this.record,
        user: this.$auth.user || {},
        recordID: (this.record || {}).recordID || NoID,
        ownerID: (this.record || {}).ownedBy || NoID,
        userID: (this.$auth.user || {}).userID || NoID,
      })

      return interpolatedURL || blank
    },
  },

  mounted () {
    this.refreshBlock(this.refresh)
    this.createEvents()
  },

  beforeDestroy () {
    this.destroyEvents()
  },

  methods: {
    refresh () {
      this.$refs.iframe.src = this.src
    },

    createEvents () {
      this.$root.$on('record-field-change', this.refetchOnPrefilterValueChange)
    },

    refetchOnPrefilterValueChange ({ fieldName }) {
      const { src } = this.options

      if (isFieldInFilter(fieldName, src)) {
        this.refresh()
      }
    },

    destroyEvents () {
      this.$root.$off('record-field-change', this.refetchOnPrefilterValueChange)
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 78 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

