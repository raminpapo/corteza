# CChart.vue

## File Metadata
- **Path**: `lib/vue/src/components/chart/CChart.vue`
- **Size**: 584 bytes
- **Language**: vue
- **Lines**: 36

## Source Code

```vue
<template>
  <e-charts
    ref="chart"
    :option="chart"
    :theme="theme"
    autoresize
    class="position-absolute w-100 h-100 overflow-hidden"
    v-on="$listeners"
  />
</template>

<script>
import { shared } from '@cortezaproject/corteza-js'

export default {
  props: {
    chart: {
      type: shared.Chart,
      required: true,
    }
  },

  computed: {
    theme () {
      const { darkMode } = this.chart || {}
      return darkMode ? 'dark' : 'light'
    }
  },

  beforeDestroy () {
    if (this.$refs.chart) {
      this.$refs.chart.dispose()
    }
  }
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

