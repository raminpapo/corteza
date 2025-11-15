# Text.vue

## File Metadata
- **Path**: `client/web/compose/src/components/PageBlocks/Navigation/NavTypes/Text.vue`
- **Size**: 468 bytes
- **Language**: vue
- **Lines**: 32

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
  </tr>
</template>

<script>
import base from './base'

export default {
  extends: base,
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

This file contains 32 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

