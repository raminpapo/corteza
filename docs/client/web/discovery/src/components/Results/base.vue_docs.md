# base.vue

## File Metadata
- **Path**: `client/web/discovery/src/components/Results/base.vue`
- **Size**: 1,028 bytes
- **Language**: vue
- **Lines**: 62

## Source Code

```vue
<script>
import TextHighlight from 'vue-text-highlight'

export default {
  components: {
    TextHighlight,
  },

  props: {
    index: {
      type: Number,
      required: true,
    },
    hit: {
      type: Object,
      required: true,
    },
    showMap: {
      type: Boolean,
      required: true,
    },
  },

  data () {
    return {
      defaultBlacklistedFields: ['deleted', 'created', 'updated', 'security'],
    }
  },

  computed: {
    blacklistedFields () {
      return this.defaultBlacklistedFields
    },

    query () {
      return [this.$route.query.query || '']
    },
  },

  methods: {
    limitData () {
      const out = {}
      const limit = 5

      if (this.hit.value) {
        let counter = 0

        for (const key in this.hit.value) {
          const value = this.hit.value[key]

          if (counter < limit && !!value && this.blacklistedFields.indexOf(key) < 0) {
            out[key] = value
            counter++
          }
        }
      }

      return out
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 62 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

