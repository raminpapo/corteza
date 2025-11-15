# vite.config.ts

## File Metadata
- **Path**: `server/webconsole/vite.config.ts`
- **Size**: 410 bytes
- **Language**: typescript
- **Lines**: 17

## Source Code

```typescript
import { fileURLToPath, URL } from "url";

import { defineConfig } from "vite";
import vue from "@vitejs/plugin-vue";

// https://vitejs.dev/config/
export default defineConfig({
  base: '/console/ui/',
  plugins: [vue()],
  resolve: {
    alias: {
    // eslint-disable-next-line @typescript-eslint/ban-ts-comment
    // @ts-ignore
      "@": fileURLToPath(new URL("./src", import.meta.url)),
    },
  },
});

```



## Overview

https://vitejs.dev/config/

This file contains 17 lines of typescript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

