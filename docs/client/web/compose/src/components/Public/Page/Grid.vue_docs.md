# Grid.vue

## File Metadata
- **Path**: `client/web/compose/src/components/Public/Page/Grid.vue`
- **Size**: 748 bytes
- **Language**: vue
- **Lines**: 46

## Source Code

```vue
<template>
  <grid
    :blocks="blocks"
    :editable="false"
  >
    <template
      slot-scope="{ index, block }"
    >
      <page-block
        v-bind="{ ...$attrs }"
        :page="page"
        :blocks="blocks"
        :block="block"
        :block-index="index"
        class="p-2"
        v-on="$listeners"
      />
    </template>
  </grid>
</template>
<script>
import Grid from '../../Common/Grid'
import PageBlock from '../../PageBlocks'
import { compose } from '@cortezaproject/corteza-js'

export default {
  name: 'PublicGrid',

  components: {
    Grid,
    PageBlock,
  },

  props: {
    page: {
      type: compose.Page,
      required: true,
    },

    blocks: {
      type: Array,
      required: true,
    },
  },
}
</script>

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

