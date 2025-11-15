# Mailbox.vue

## File Metadata
- **Path**: `client/web/compose/src/components/PageBlocks/Nylas/Components/Mailbox.vue`
- **Size**: 522 bytes
- **Language**: vue
- **Lines**: 31

## Source Code

```vue
<template>
  <nylas-mailbox
    :id="componentID"
    :access_token="accessToken"
    :query_string="queryString"
    theme="light"
  />
</template>

<script>
import base from './base'
import '@nylas/components-mailbox'

export default {
  extends: base,

  props: {
    prefillValues: {
      type: Object,
      default: () => ({}),
    },
  },

  computed: {
    queryString () {
      const { queryString = '' } = this.prefillValues
      return queryString ? `from=${queryString}` : undefined
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 31 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

