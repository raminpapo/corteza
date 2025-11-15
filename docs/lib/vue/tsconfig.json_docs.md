# tsconfig.json

## File Metadata
- **Path**: `lib/vue/tsconfig.json`
- **Size**: 706 bytes
- **Language**: json
- **Lines**: 38

## Source Code

```json
{
  "compilerOptions": {
    "target": "es6",
    "lib": [
      "es2017",
      "es2015",
      "DOM"
    ],
    "typeRoots": [
      "./node_modules/@types",
      "./src/types"
    ],
    "module": "esnext",
    "moduleResolution": "node",
    "allowJs": true,
    "noEmit": false,
    "allowSyntheticDefaultImports": true,
    "declaration": true,
    "sourceMap": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "experimentalDecorators": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "outDir": "dist"
  },

  "include": [
    "./src/**/*"
  ],

  "typeRoots": ["./node_modules/@types"],

  "exclude": [
    "./src/**/*.test.ts",
    "node_modules"
  ]
}

```



## Overview

This is a json file.

This file contains 38 lines of json code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

