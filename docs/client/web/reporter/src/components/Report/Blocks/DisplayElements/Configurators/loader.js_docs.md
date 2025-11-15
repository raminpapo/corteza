# loader.js

## File Metadata
- **Path**: `client/web/reporter/src/components/Report/Blocks/DisplayElements/Configurators/loader.js`
- **Size**: 224 bytes
- **Language**: javascript
- **Lines**: 15

## Source Code

```javascript
import Text from './Text'
import Chart from './Chart'
import Table from './Table'
import Metric from './Metric'

const Registry = {
  Text,
  Chart,
  Table,
  Metric,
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

