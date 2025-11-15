# index.vue

## File Metadata
- **Path**: `client/web/compose/src/components/PageBlocks/CalendarConfigurator/index.vue`
- **Size**: 576 bytes
- **Language**: vue
- **Lines**: 35

## Source Code

```vue
<template>
  <div>
    <b-tab :title="$t('calendar.viewLabel')">
      <calendar-display
        v-bind="$attrs"
        v-on="$listeners"
      />
    </b-tab>

    <b-tab :title="$t('calendar.feedLabel')">
      <feed-source
        v-bind="$attrs"
        v-on="$listeners"
      />
    </b-tab>
  </div>
</template>

<script>
import FeedSource from './FeedSource'
import CalendarDisplay from './CalendarDisplay'

export default {
  i18nOptions: {
    namespaces: 'block',
  },

  components: {
    CalendarDisplay,
    FeedSource,
  },

  inheritAttrs: false,
}
</script>

```



## Overview

This is a vue file.

This file contains 35 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

