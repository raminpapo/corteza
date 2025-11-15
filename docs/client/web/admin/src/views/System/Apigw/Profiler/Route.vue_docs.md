# Route.vue

## File Metadata
- **Path**: `client/web/admin/src/views/System/Apigw/Profiler/Route.vue`
- **Size**: 1,082 bytes
- **Language**: vue
- **Lines**: 56

## Source Code

```vue
<template>
  <b-container
    class="pt-2 pb-3"
  >
    <c-content-header
      :title="title"
    >
      <span
        class="text-nowrap"
      >
        <b-button
          v-if="$Settings.get('apigw.profiler.enabled', false)"
          class="ml-2"
          variant="info"
          :to="{ name: 'system.apigw.profiler' }"
        >
          {{ $t('label') }}
        </b-button>
      </span>
    </c-content-header>

    <c-profiler-route-hits
      :route="$route.params.routeID"
    />
  </b-container>
</template>

<script>
import CProfilerRouteHits from 'corteza-webapp-admin/src/components/Apigw/Profiler/CProfilerRouteHits'

export default {
  components: {
    CProfilerRouteHits,
  },

  i18nOptions: {
    namespaces: ['system.apigw'],
    keyPrefix: 'profiler',
  },

  watch: {
    '$route.params.routeID': {
      immediate: true,
      handler () {
        this.title = `${this.$t('title')} - ${this.decodeRouteID(this.$route.params.routeID)}`
      },
    },
  },

  methods: {
    decodeRouteID (routeID) {
      return atob(routeID)
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 56 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

