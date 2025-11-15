# testall.sh

## File Metadata
- **Path**: `server/vendor/github.com/cespare/xxhash/v2/testall.sh`
- **Size**: 282 bytes
- **Language**: bash
- **Lines**: 10

## Source Code

```bash
#!/bin/bash
set -eu -o pipefail

# Small convenience script for running the tests with various combinations of
# arch/tags. This assumes we're running on amd64 and have qemu available.

go test ./...
go test -tags purego ./...
GOARCH=arm64 go test
GOARCH=arm64 go test -tags purego

```



## Overview

!/bin/bash

This file contains 10 lines of bash code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

