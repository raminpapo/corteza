# go.test.sh

## File Metadata
- **Path**: `server/vendor/github.com/doug-martin/goqu/v9/go.test.sh`
- **Size**: 114 bytes
- **Language**: bash
- **Lines**: 6

## Source Code

```bash
#!/usr/bin/env bash

set -e
echo "" > coverage.txt

go test -race -coverprofile=coverage.txt -coverpkg=./... ./...
```



## Overview

!/usr/bin/env bash

This file contains 6 lines of bash code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

