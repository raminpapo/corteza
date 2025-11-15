# CTranslatorButton.vue

## File Metadata
- **Path**: `client/web/compose/src/components/Translator/CTranslatorButton.vue`
- **Size**: 1,767 bytes
- **Language**: vue
- **Lines**: 101

## Source Code

```vue
<template>
  <b-button
    v-b-tooltip.noninteractive.hover="{ title: tooltip, container: '#body' }"
    data-test-id="button-translation"
    :variant="buttonVariant"
    :class="buttonClass"
    :disabled="disabled"
    :size="size"
    @click="onClick"
  >
    <slot>
      <font-awesome-icon :icon="['fas', 'language']" />
    </slot>
  </b-button>
</template>
<script lang="js">
import { library } from '@fortawesome/fontawesome-svg-core'
import { faLanguage } from '@fortawesome/free-solid-svg-icons'

library.add(faLanguage)

export default {
  props: {
    buttonVariant: {
      type: String,
      default: 'extra-light',
    },

    buttonClass: {
      type: String,
      default: '',
    },

    size: {
      type: String,
      default: 'md',
    },

    disabled: {
      type: Boolean,
      default: () => false,
    },

    resource: {
      type: String,
      required: true,
    },

    /**
     * See CTranslatorForm for description
     */
    highlightKey: {
      type: String,
      default: '',
    },

    tooltip: {
      type: String,
      default: '',
    },

    titles: {
      type: Object,
      default: () => ({}),
    },

    fetcher: {
      type: Function,
      default: undefined,
    },

    updater: {
      type: Function,
      default: undefined,
    },

    keyPrettyfier: {
      type: Function,
      default: undefined,
    },
  },

  methods: {
    onClick () {
      this.$root.$emit('c-translator', {
        resource: this.resource,
        titles: this.titles,
        highlightKey: this.highlightKey,
        fetcher: this.fetcher,
        updater: this.updater,
        keyPrettyfier: this.keyPrettyfier,
      })
    },
  },
}
</script>
<style lang="scss" scoped>
.pointer {
  cursor: pointer;
}
</style>

```



## Overview

This is a vue file.

This file contains 101 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

