# ContentBase.vue

## File Metadata
- **Path**: `client/web/compose/src/components/PageBlocks/ContentBase.vue`
- **Size**: 825 bytes
- **Language**: vue
- **Lines**: 38

## Source Code

```vue
<template>
  <wrap
    v-bind="$props"
    v-on="$listeners"
  >
    <div
      class="rt-content px-3 py-2"
    >
      <p
        :style="{ 'white-space': 'pre-wrap' }"
        v-html="contentBody"
      />
    </div>
  </wrap>
</template>
<script>
import base from './base'
import { evaluatePrefilter } from 'corteza-webapp-compose/src/lib/record-filter'
import { NoID } from '@cortezaproject/corteza-js'

export default {
  extends: base,

  computed: {
    contentBody () {
      const { body = '' } = this.options

      return evaluatePrefilter(body, {
        record: this.record,
        user: this.$auth.user || {},
        recordID: (this.record || {}).recordID || NoID,
        ownerID: (this.record || {}).ownedBy || NoID,
        userID: (this.$auth.user || {}).userID || NoID,
      })
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 38 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

