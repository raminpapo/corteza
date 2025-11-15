# test-architectures.sh

## File Metadata
- **Path**: `server/vendor/github.com/minio/sha256-simd/test-architectures.sh`
- **Size**: 461 bytes
- **Language**: bash
- **Lines**: 15

## Source Code

```bash
#!/bin/sh

set -e

go tool dist list | while IFS=/ read os arch; do
    echo "Checking $os/$arch..."
    echo " normal"
    GOARCH=$arch GOOS=$os go build -o /dev/null ./...
    echo " noasm"
    GOARCH=$arch GOOS=$os go build -tags noasm -o /dev/null ./...
    echo " appengine"
    GOARCH=$arch GOOS=$os go build -tags appengine -o /dev/null ./...
    echo " noasm,appengine"
    GOARCH=$arch GOOS=$os go build -tags 'appengine noasm' -o /dev/null ./...
done

```



## Overview

!/bin/sh

This file contains 15 lines of bash code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

