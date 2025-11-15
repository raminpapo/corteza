# Export.vue

## File Metadata
- **Path**: `client/web/privacy/src/components/Requests/Viewer/Export.vue`
- **Size**: 1,355 bytes
- **Language**: vue
- **Lines**: 66

## Source Code

```vue
<template>
  <div
    class="p-3"
  >
    <b-form-group
      :label="$t('data-type.label')"
      label-class="text-primary"
    >
      <span
        data-test-id="span-data-type"
        class="ml-2"
      >
        {{ dataType }}
      </span>
    </b-form-group>

    <b-form-group
      :label="$t('date-range.label')"
      label-class="text-primary"
    >
      <span
        data-test-id="span-date-range"
        class="ml-2"
      >
        {{ $t(`date-range.${payload.range}`) }}
      </span>
    </b-form-group>

    <b-form-group
      :label="$t('file-format.label')"
      label-class="text-primary"
    >
      <span
        data-test-id="span-file-format"
        class="ml-2"
      >
        {{ $t(`file-format.${payload.format}`) }}
      </span>
    </b-form-group>
  </div>
</template>

<script>
import base from './base'

export default {
  extends: base,

  i18nOptions: {
    namespaces: 'request',
    keyPrefix: 'view.export',
  },

  computed: {
    dataType () {
      const { profile = false, application = false } = this.payload
      return [
        { label: this.$t('data-type.profile-information'), include: profile },
        { label: this.$t('data-type.application-data'), include: application },
      ].filter(({ include }) => include)
        .map(({ label }) => label)
        .join(', ')
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 66 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

