# CLoaderLogo.vue

## File Metadata
- **Path**: `lib/vue/src/components/loader/CLoaderLogo.vue`
- **Size**: 542 bytes
- **Language**: vue
- **Lines**: 43

## Source Code

```vue
<template>
  <b-container
    fluid
    class="d-flex justify-content-center vh-100 logo"
  >
    <img
      v-if="logo"
      :src="logo"
      class="w-25 my-auto"
    >
  </b-container>
</template>

<script>
export default {
  props: {
    logo: {
      type: String,
      default: () => ''
    },
  },
}
</script>

<style lang="scss" scoped>
.logo {
  img {
    animation: pulse 4.2s infinite;
  }

  @keyframes pulse {
    0% {
      opacity: 0;
    }
    65% {
      opacity: 1;
    }
    100% {
      opacity: 0;
    }
  }
}
</style>

```



## Overview

This is a vue file.

This file contains 43 lines of vue code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

