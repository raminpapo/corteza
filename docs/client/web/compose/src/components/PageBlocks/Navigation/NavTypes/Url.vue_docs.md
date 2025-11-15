# Url.vue

## File Metadata
- **Path**: `client/web/compose/src/components/PageBlocks/Navigation/NavTypes/Url.vue`
- **Size**: 1,324 bytes
- **Language**: vue
- **Lines**: 75

## Source Code

```vue
<template>
  <tr>
    <td />
    <td>
      <b-form-group
        :label="$t('navigation.fieldLabel')"
        label-class="text-primary"
      >
        <b-form-input
          v-model="options.item.label"
          type="text"
        />
      </b-form-group>
    </td>
    <td>
      <b-form-group
        :label="$t('navigation.url')"
        label-class="text-primary"
      >
        <b-form-input
          v-model="options.item.url"
          type="text"
        />
      </b-form-group>
    </td>
    <td>
      <b-form-group
        :label="$t('navigation.openIn')"
        label-class="text-primary"
      >
        <b-form-select
          v-model="options.item.target"
          :options="openInType"
        />
      </b-form-group>
    </td>
  </tr>
</template>

<script>
import base from './base'

export default {
  extends: base,

  data () {
    return {
      value: {},
      openInType: [
        { value: 'sameTab', text: this.$t('navigation.sameTab') },
        { value: 'newTab', text: this.$t('navigation.newTab') },
      ],
    }
  },

  beforeDestroy () {
    this.setDefaultValues()
  },

  methods: {
    setDefaultValues () {
      this.value = {}
      this.openInType = []
    },
  },
}
</script>

<style lang="scss" scoped>
th,
td {
  padding-left: 15px;
  padding-right: 15px;
}
</style>

```



## Overview

This is a vue file.

This file contains 75 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

