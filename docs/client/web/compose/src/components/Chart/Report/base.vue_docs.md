# base.vue

## File Metadata
- **Path**: `client/web/compose/src/components/Chart/Report/base.vue`
- **Size**: 1,573 bytes
- **Language**: vue
- **Lines**: 88

## Source Code

```vue
<script>
import { compose, NoID } from '@cortezaproject/corteza-js'

export default {
  i18nOptions: {
    namespaces: 'chart',
  },

  props: {
    report: {
      type: Object,
      required: false,
      default: undefined,
    },

    chart: {
      type: compose.Chart,
      default: () => new compose.Chart(),
    },

    modules: {
      type: Array,
      required: true,
    },

    supportedMetrics: {
      type: Number,
      required: false,
      default: -1,
    },

    // Specifies what field kinds are supported as a dimension field
    dimensionFieldKind: {
      type: Array,
      required: false,
      default: () => [
        'DateTime',
        'Select',
        'Number',
        'Bool',
        'String',
        'Record',
        'User',
      ],
    },

    usesDimensionsField: {
      type: Boolean,
      default: true,
    },

    unSkippable: {
      type: Boolean,
      required: false,
      default: false,
    },
  },

  data () {
    return {
      checkboxLabel: {
        on: this.$t('general:label.yes'),
        off: this.$t('general:label.no'),
      },

      formatOptions: [
        { value: 'custom', text: this.$t('edit.formatting.presetFormats.options.custom') },
        { value: 'accounting', text: this.$t('edit.formatting.presetFormats.options.accounting') },
      ],
    }
  },

  computed: {
    editReport: {
      get () {
        return this.report
      },
      set (v) {
        this.$emit('update:report', v)
      },
    },

    isNew () {
      return this.chart.chartID === NoID
    },
  },
}
</script>

```



## Overview

This is a vue file.

This file contains 88 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

