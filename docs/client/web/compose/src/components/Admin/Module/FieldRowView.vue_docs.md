# FieldRowView.vue

## File Metadata
- **Path**: `client/web/compose/src/components/Admin/Module/FieldRowView.vue`
- **Size**: 509 bytes
- **Language**: vue
- **Lines**: 36

## Source Code

```vue
<template>
  <tr>
    <td class="pr-2" />

    <td style="width: 250px;">
      {{ field.name }}
      <b-badge
        v-if="field.omit"
        variant="info"
        class="ml-2 align-middle"
      >
        {{ $t('unavailable') }}
      </b-badge>
    </td>

    <td style="width: 250px;">
      {{ field.label }}
    </td>

    <td>
      {{ field.kind }}
    </td>
  </tr>
</template>

<script>

export default {
  props: {
    field: {
      type: Object,
      required: true,
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 36 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

