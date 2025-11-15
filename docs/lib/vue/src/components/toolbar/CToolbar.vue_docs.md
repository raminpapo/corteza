# CToolbar.vue

## File Metadata
- **Path**: `lib/vue/src/components/toolbar/CToolbar.vue`
- **Size**: 819 bytes
- **Language**: vue
- **Lines**: 30

## Source Code

```vue
<template>
  <div
    class="c-toolbar d-flex flex-column flex-sm-row bg-white p-3 gap-1 flex-wrap"
  >
    <div
      class="d-flex align-items-center flex-sm-grow-0 flex-sm-shrink-0 flex-fill fill-width gap-1 flex-wrap"
    >
      <slot name="start" />
    </div>

    <div
      class="d-flex align-items-center flex-sm-grow-0 flex-sm-shrink-0 flex-fill fill-width gap-1 flex-wrap ml-sm-auto"
    >
      <slot name="center" class="d-flex align-items-center flex-sm-grow-0 flex-sm-shrink-0 flex-fill fill-width gap-1 flex-wrap ml-sm-auto" />

    </div>

    <div
      class="d-flex align-items-center flex-sm-grow-0 flex-sm-shrink-0 flex-fill fill-width gap-1 flex-wrap ml-sm-auto"
    >
      <slot name="end" />
    </div>
  </div>
</template>

<style scoped lang="scss">
.fill-width > * {
  flex: 1;
}
</style>
```



## Overview

This is a vue file.

This file contains 30 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

