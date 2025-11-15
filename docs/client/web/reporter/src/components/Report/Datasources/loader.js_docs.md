# loader.js

## File Metadata
- **Path**: `client/web/reporter/src/components/Report/Datasources/loader.js`
- **Size**: 316 bytes
- **Language**: javascript
- **Lines**: 15

## Source Code

```javascript
import { default as Load } from './Load'
import { default as Link } from './Link'
import { default as Join } from './Join'
import { default as Aggregate } from './Aggregate'

const Registry = {
  load: Load,
  link: Link,
  join: Join,
  aggregate: Aggregate,
}

export default function (k) {
  return Registry[k]
}

```



## Overview

This is a javascript file.

This file contains 15 lines of javascript code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

