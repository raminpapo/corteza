# Rule.vue

## File Metadata
- **Path**: `lib/vue/src/components/permissions/form/Rule.vue`
- **Size**: 1,520 bytes
- **Language**: vue
- **Lines**: 98

## Source Code

```vue
<template>
  <div
    :data-test-id="title || `${operation} on ${resource}`"
  >
    <p
      :title="title || `${operation} on ${resource}`"
      class="mb-1 text-truncate"
    >
      {{ title || `${operation} on ${resource}` }}
    </p>

    <access
      :access="access"
      :current="current"
      :enabled="enabled"
      class="w-100"
      @update="onUpdate"
    />
  </div>
</template>
<script lang="js">
import Access from './Access.vue'

export default {
  i18nOptions: {
    namespaces: 'permissions',
  },

  components: {
    Access,
  },

  props: {
    resource: {
      type: String,
      required: true,
    },

    operation: {
      type: String,
      required: true,
    },

    title: {
      type: String,
      required: false,
      default: undefined,
    },

    description: {
      type: String,
      required: false,
      default: undefined,
    },

    enabled: {
      type: Boolean,
      default: true,
    },

    access: {
      type: String,
      required: false,
      default: 'inherit',
    },

    current: {
      type: String,
      required: false,
      default: 'inherit',
    },
  },

  computed: {
    isChanged () {
      return this.access !== this.current
    },
  },

  methods: {
    onUpdate (access) {
      this.emit(access)
    },

    onReset () {
      this.emit(this.current)
    },

    emit (access) {
      this.$emit('update', {
        resource: this.resource,
        operation: this.operation,
        access,
      })
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 98 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

