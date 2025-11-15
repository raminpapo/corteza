# CLocation.vue

## File Metadata
- **Path**: `client/web/admin/src/components/CLocation.vue`
- **Size**: 1,429 bytes
- **Language**: vue
- **Lines**: 86

## Source Code

```vue
<template>
  <div>
    <b-button
      variant="link"
      rounded
      class="p-0"
      @click="openMap"
    >
      <font-awesome-icon
        :icon="['fas', 'map-marked-alt']"
      />
    </b-button>

    <b-modal
      v-model="map.show"
      size="lg"
      title="Map"
      body-class="p-0"
      hide-header
      hide-footer
    >
      <c-map
        :map="map"
        :markers="[{ value }]"
        style="height: 75vh; width: 100%;"
        @on-marker-click="removeMarker"
        @on-map-click="placeMarker"
      />
    </b-modal>
  </div>
</template>

<script>
import { components } from '@cortezaproject/corteza-vue'

const { CMap } = components

export default {
  components: {
    CMap,
  },

  props: {
    value: {
      type: Array,
      required: true,
    },

    editable: {
      type: Boolean,
      default: false,
    },
  },

  data () {
    return {
      map: {
        show: false,
        zoom: 3,
        center: [30, 30],
        rotation: 0,
        attribution: '&copy; <a target="_blank" rel="noopener noreferrer" href="http://osm.org/copyright">OpenStreetMap</a>',
      },
    }
  },

  methods: {
    openMap () {
      this.map.show = true
    },

    placeMarker ({ latlng = {} }) {
      const { lat = 0, lng = 0 } = latlng
      this.$emit('input', [lat, lng])
    },

    removeMarker () {
      this.$emit('input', [])
    },
  },
}
</script>

<style lang="scss">

</style>

```



## Overview

This is a vue file.

This file contains 86 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

