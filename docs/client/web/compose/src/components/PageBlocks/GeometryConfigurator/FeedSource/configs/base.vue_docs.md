# base.vue

## File Metadata
- **Path**: `client/web/compose/src/components/PageBlocks/GeometryConfigurator/FeedSource/configs/base.vue`
- **Size**: 330 bytes
- **Language**: vue
- **Lines**: 20

## Source Code

```vue
<script>
/**
 * Provides base for each feed configurator.
 * Define common props, methods, ... in here.
 */
export default {
  props: {
    feed: {
      type: Object,
      required: true,
      default: () => ({}),
    },
    modules: {
      type: Array,
      required: false,
      default: () => [],
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 20 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

