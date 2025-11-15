# base.vue

## File Metadata
- **Path**: `client/web/privacy/src/components/Requests/Viewer/base.vue`
- **Size**: 236 bytes
- **Language**: vue
- **Lines**: 17

## Source Code

```vue
<script>
export default {
  props: {
    request: {
      type: Object,
      required: true,
    },
  },

  computed: {
    payload () {
      const { payload = [] } = this.request || {}
      return payload[0]
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 17 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

