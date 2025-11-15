# tsconfig.json

## File Metadata
- **Path**: `lib/js/tsconfig.json`
- **Size**: 523 bytes
- **Language**: json
- **Lines**: 30

## Source Code

```json
{
  "compilerOptions": {
    "target": "es6",
    "module": "esnext",
    "lib": [
      "es2017",
      "es2015"
    ],
    "moduleResolution": "node",
    "declaration": true,
    "strict": true,
    "allowSyntheticDefaultImports": true,
    "forceConsistentCasingInFileNames": true,
    "sourceMap": true,
    "outDir": "dist",
    "esModuleInterop": true
  },

  "include": [
    "./src/**/*"
  ],

  "typeRoots": ["./node_modules/@types"],

  "exclude": [
    "./src/**/*.test.ts",
    "node_modules",
    "usr"
  ]
}

```



## Overview

This is a json file.

This file contains 30 lines of json code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

