# AutomationConfigurator.vue

## File Metadata
- **Path**: `client/web/compose/src/components/PageBlocks/AutomationConfigurator.vue`
- **Size**: 299 bytes
- **Language**: vue
- **Lines**: 20

## Source Code

```vue
<template>
  <automation-tab
    v-bind="$props"
    :buttons.sync="options.buttons"
  />
</template>
<script>
import base from './base'
import AutomationTab from './Shared/AutomationTab'

export default {
  name: 'Automation',

  components: {
    AutomationTab,
  },

  extends: base,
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

