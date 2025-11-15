# index.vue

## File Metadata
- **Path**: `client/web/privacy/src/components/Requests/Editor/index.vue`
- **Size**: 569 bytes
- **Language**: vue
- **Lines**: 40

## Source Code

```vue
<template>
  <div
    class="d-flex flex-column h-100"
  >
    <portal to="topbar-title">
      {{ $t(`request:kind.${kind}`) }}
    </portal>

    <component
      :is="kind"
      v-on="$listeners"
    />
  </div>
</template>

<script>
import Correct from './Correct'
import Delete from './Delete'
import Export from './Export'

export default {
  i18nOptions: {
    namespaces: 'request',
    keyPrefix: 'edit',
  },

  components: {
    Correct,
    Delete,
    Export,
  },

  props: {
    kind: {
      type: String,
      required: true,
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 40 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

