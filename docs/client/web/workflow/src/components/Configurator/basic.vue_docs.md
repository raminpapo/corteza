# basic.vue

## File Metadata
- **Path**: `client/web/workflow/src/components/Configurator/basic.vue`
- **Size**: 1,588 bytes
- **Language**: vue
- **Lines**: 72

## Source Code

```vue
<template>
  <div>
    <b-form-group
      :label="$t('general:label.label')"
      label-class="text-primary"
    >
      <b-form-input
        v-model="label"
        @input="$emit('update-value', $event)"
      />
    </b-form-group>

    <!-- <b-form-group
      v-if="getSelectedItemConfigJSON"
      label="Config"
    >
      <b-form-textarea
        v-model="getSelectedItemConfigJSON"
        rows="10"
      />
    </b-form-group> -->
  </div>
</template>

<script>
import base from './base'

export default {
  extends: base,

  computed: {
    // Ignores exclusiveGateway indexes (#n)
    label: {
      get () {
        if (this.getSourceType) {
          if (this.getSourceType === 'gatewayExclusive') {
            /* eslint-disable no-unused-vars */
            const [edgeID, ...rest] = this.item.node.value.split(' - ')
            return rest.join(' - ')
          }
        }

        return this.item.node.value
      },

      set (label) {
        if (this.getSourceType) {
          if (this.getSourceType === 'gatewayExclusive') {
            /* eslint-disable no-unused-vars */
            const [edgeID, ...rest] = this.item.node.value.split(' - ')
            const newLabel = [edgeID]
            if (label) {
              newLabel.push(label)
            }
            label = newLabel.join(' - ')
          }
        }

        this.item.node.value = label
      },
    },

    getSourceType () {
      const { source } = this.item.node
      if (source && source.style) {
        return source.style
      }
      return undefined
    },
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

