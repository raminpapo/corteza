# rollup.config.js

## File Metadata
- **Path**: `lib/js/rollup.config.js`
- **Size**: 694 bytes
- **Language**: javascript
- **Lines**: 39

## Source Code

```javascript
import typescript from 'rollup-plugin-typescript2'
import resolve from '@rollup/plugin-node-resolve'
import commonjs from 'rollup-plugin-commonjs'
import pkg from './package.json'

export default {
  input: 'src/index.ts',
  output: [
    {
      file: pkg.main,
      format: 'cjs',
      sourcemap: true,
    },
    {
      file: pkg.module,
      format: 'es',
      sourcemap: true,
    },
  ],

  external: [
    ...Object.keys(pkg.dependencies || {}),
    ...Object.keys(pkg.peerDependencies || {}),
    'fs',
  ],

  plugins: [
    typescript({
      typescript: require('typescript'),
    }),

    resolve({
      main: true,
      preferBuiltins: true,
    }),

    commonjs(),
  ],
}

```



## Overview

This is a javascript file.

This file contains 39 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

