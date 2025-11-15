# User.vue

## File Metadata
- **Path**: `client/web/discovery/src/components/Results/User.vue`
- **Size**: 1,477 bytes
- **Language**: vue
- **Lines**: 69

## Source Code

```vue
<template>
  <b-overlay>
    <b-card-header class="border-bottom">
      <div class="d-flex align-items-center mb-3 justify-content-between">
        <h5
          class="text-primary text-capitalize text-truncate mr-2 mb-0"
        >
          {{ $t('types.user') }}
        </h5>

        <b-avatar
          v-b-tooltip.noninteractive.hover="{ title: $t('types.user'), container: '#body' }"
          size="sm"
          class="align-center bg-light text-dark"
        />
      </div>

      <div class="d-flex justify-content-between small">
        <slot name="header" />
      </div>
    </b-card-header>

    <b-card-body class="pb-0">
      <div
        v-for="(value, name, i) in limitData()"
        :key="i"
        class="d-flex flex-column mb-3"
      >
        <label
          class="text-capitalize text-primary mb-0"
        >
          {{ name }}
        </label>
        <div class="mt-1">
          <text-highlight
            :queries="query"
            highlight-style="padding: 0 0.05rem;"
          >
            {{ value }}
          </text-highlight>
        </div>
      </div>
    </b-card-body>
  </b-overlay>
</template>

<script>
import base from './base'

export default {
  i18nOptions: {
    namespaces: 'filters',
  },

  extends: base,

  computed: {
    blacklistedFields () {
      return [
        ...this.defaultBlacklistedFields,
        'meta',
        'fields',
        'namespace',
        'labels',
      ]
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 69 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

