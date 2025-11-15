# ColumnSelector.vue

## File Metadata
- **Path**: `client/web/reporter/src/components/Common/ColumnSelector.vue`
- **Size**: 719 bytes
- **Language**: vue
- **Lines**: 46

## Source Code

```vue
<template>
  <c-input-select
    :value="value"
    :options="columns"
    :get-option-label="getColumnLabel"
    :get-option-key="getOptionKey"
    :placeholder="$t('general:label.none')"
    :reduce="r => r.name"
    append-to-body
    v-on="$listeners"
  />
</template>

<script>
export default {

  props: {
    columns: {
      type: Array,
      required: true,
    },

    value: {
      type: String,
      default: '',
    },
  },

  methods: {
    getColumnLabel ({ name, label }) {
      return `${label} (${name})`
    },

    getOptionKey ({ name }) {
      return name
    },
  },
}
</script>

<style lang="scss">
.column-selector {
  min-width: 15vw !important;
  max-width: 150px !important;
}
</style>

```



## Overview

This is a vue file.

This file contains 46 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

