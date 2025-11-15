# index.ts

## File Metadata
- **Path**: `lib/js/src/compose/helpers/index.ts`
- **Size**: 479 bytes
- **Language**: typescript
- **Lines**: 15

## Source Code

```typescript
import yaml from 'js-yaml'
import fs from 'fs'
import { Module } from '../types/module'

export function getModuleFromYaml (moduleName: string, yamlPath: string): Module|undefined {
  const data = yaml.safeLoadAll(fs.readFileSync(yamlPath, 'utf8'))
  const mod = data[0].modules[moduleName]
  if (mod) {
    // Convert fields from object to array
    mod.fields = Object.keys(mod.fields).map((k) => mod.fields[k])
    return new Module(mod)
  } else {
    return undefined
  }
}

```



## Overview

This is a typescript file.

This file contains 15 lines of typescript code.

## Detailed Analysis

**Exports**: getModuleFromYaml

**Functions**: getModuleFromYaml

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

