# extract_failed_tests.sh

## File Metadata
- **Path**: `server/vendor/github.com/dop251/goja/extract_failed_tests.sh`
- **Size**: 79 bytes
- **Language**: bash
- **Lines**: 3

## Source Code

```bash
#!/bin/sh

sed -En 's/^.*FAIL: TestTC39\/tc39\/(test\/.*.js).*$/"\1": true,/p'

```



## Overview

!/bin/sh

This file contains 3 lines of bash code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

