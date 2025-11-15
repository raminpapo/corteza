# test.sh

## File Metadata
- **Path**: `server/vendor/github.com/modern-go/concurrent/test.sh`
- **Size**: 289 bytes
- **Language**: bash
- **Lines**: 12

## Source Code

```bash
#!/usr/bin/env bash

set -e
echo "" > coverage.txt

for d in $(go list ./... | grep -v vendor); do
    go test -coverprofile=profile.out -coverpkg=github.com/modern-go/concurrent $d
    if [ -f profile.out ]; then
        cat profile.out >> coverage.txt
        rm profile.out
    fi
done

```



## Overview

!/usr/bin/env bash

This file contains 12 lines of bash code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

