# RecordRevisionsSettings.vue

## File Metadata
- **Path**: `client/web/compose/src/components/Admin/Module/RecordRevisionsSettings.vue`
- **Size**: 914 bytes
- **Language**: vue
- **Lines**: 43

## Source Code

```vue
<template>
  <div
    v-if="module"
  >
    <b-form-group>
      <b-form-checkbox
        v-model="module.config.recordRevisions.enabled"
      >
        {{ $t('enabled') }}
      </b-form-checkbox>
    </b-form-group>

    <b-form-group
      :label="$t('ident.label')"
      :description="$t('ident.description', { interpolation: { prefix: '{{{', suffix: '}}}' } })"
      label-class="text-primary"
    >
      <b-form-input
        v-model="module.config.recordRevisions.ident"
        :disabled="!module.config.recordRevisions.enabled"
        :placeholder="$t('ident.placeholder')"
      />
    </b-form-group>
  </div>
</template>

<script>
import { compose } from '@cortezaproject/corteza-js'

export default {
  i18nOptions: {
    namespaces: 'module',
    keyPrefix: 'edit.config.record-revisions',
  },

  props: {
    module: {
      type: compose.Module,
      required: true,
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 43 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

