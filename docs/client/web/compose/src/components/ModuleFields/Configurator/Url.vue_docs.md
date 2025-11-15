# Url.vue

## File Metadata
- **Path**: `client/web/compose/src/components/ModuleFields/Configurator/Url.vue`
- **Size**: 875 bytes
- **Language**: vue
- **Lines**: 41

## Source Code

```vue
<template>
  <div>
    <div>
      <b-form-checkbox v-model="f.options.trimPath">
        {{ $t('kind.url.label') }}
      </b-form-checkbox>
    </div>
    <div>
      <b-form-checkbox v-model="f.options.trimFragment">
        {{ $t('kind.url.trimHash') }}
      </b-form-checkbox>
    </div>
    <div>
      <b-form-checkbox v-model="f.options.trimQuery">
        {{ $t('kind.url.trimQuestionMark') }}
      </b-form-checkbox>
    </div>
    <div>
      <b-form-checkbox v-model="f.options.onlySecure">
        {{ $t('kind.url.sshOnly') }}
      </b-form-checkbox>
    </div>
    <div>
      <b-form-checkbox v-model="f.options.outputPlain">
        {{ $t('kind.url.preventToLink') }}
      </b-form-checkbox>
    </div>
  </div>
</template>

<script>
import base from './base'

export default {
  i18nOptions: {
    namespaces: 'field',
  },

  extends: base,
}
</script>

```



## Overview

This is a vue file.

This file contains 41 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

