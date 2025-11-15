# tsconfig.vitest.json

## File Metadata
- **Path**: `server/webconsole/tsconfig.vitest.json`
- **Size**: 238 bytes
- **Language**: json
- **Lines**: 12

## Source Code

```json
{
  "extends": "@vue/tsconfig/tsconfig.node.json",
  "include": ["src/**/__tests__/*"],
  "compilerOptions": {
    "composite": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    },
    "types": ["node", "jsdom"]
  }
}

```



## Overview

This is a json file.

This file contains 12 lines of json code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

