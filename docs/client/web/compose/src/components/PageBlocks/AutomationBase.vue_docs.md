# AutomationBase.vue

## File Metadata
- **Path**: `client/web/compose/src/components/PageBlocks/AutomationBase.vue`
- **Size**: 1,898 bytes
- **Language**: vue
- **Lines**: 100

## Source Code

```vue
<template>
  <wrap
    v-bind="$props"
    v-on="$listeners"
  >
    <div
      v-if="processing"
      class="d-flex align-items-center justify-content-center h-100"
    >
      <b-spinner />
    </div>

    <automation-buttons
      v-else
      class="d-flex flex-wrap my-2"
      button-class="my-1 mx-3 flex-fill"
      :buttons="options.buttons"
      :automation-scripts="automationScripts"
      v-bind="$props"
    />
  </wrap>
</template>
<script>
import base from './base'
import AutomationButtons from './Shared/AutomationButtons'

export default {
  components: { AutomationButtons },
  extends: base,

  props: {
    extraEventArgs: {
      type: Object,
      default: () => ({}),
    },
  },

  data () {
    return {
      processing: false,

      automationScripts: [],

      abortableRequests: [],
    }
  },

  computed: {
    hasUIHooks () {
      return this.$UIHooks.set && !!this.$UIHooks.set.length
    },
  },

  beforeDestroy () {
    this.abortRequests()
    this.setDefaultValues()
  },

  created () {
    if (this.$UIHooks.set && !!this.$UIHooks.set.length) {
      return
    }

    this.fetchAutomationLists()
  },

  methods: {
    fetchAutomationLists () {
      this.processing = true

      const { response, cancel } = this.$ComposeAPI
        .automationListCancellable({ eventTypes: ['onManual'], excludeInvalid: true })

      this.abortableRequests.push(cancel)

      return response()
        .then(({ set = [] }) => {
          this.automationScripts = set
        })
        .finally(() => {
          setTimeout(() => {
            this.processing = false
          }, 300)
        })
    },

    setDefaultValues () {
      this.processing = false
      this.automationScripts = []
      this.abortableRequests = []
    },

    abortRequests () {
      this.abortableRequests.forEach((cancel) => {
        cancel()
      })
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 100 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

