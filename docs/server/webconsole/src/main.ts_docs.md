# main.ts

## File Metadata
- **Path**: `server/webconsole/src/main.ts`
- **Size**: 220 bytes
- **Language**: typescript
- **Lines**: 12

## Source Code

```typescript
import { createApp } from 'vue'
import { createPinia } from 'pinia'

import App from './WebConsole.vue'
import router from './views'

const app = createApp(App)

app.use(createPinia())
app.use(router)

app.mount('#app')

```



## Overview

This is a typescript file.

This file contains 12 lines of typescript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

