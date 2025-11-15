# gen.sh

## File Metadata
- **Path**: `extra/server-discovery/vendor/github.com/lestrrat-go/jwx/jwa/gen.sh`
- **Size**: 332 bytes
- **Language**: bash
- **Lines**: 14

## Source Code

```bash
#!/bin/bash

# Script to perform code generation. This exists to overcome
# the fact that go:generate doesn't really allow you to change directories

set -e

pushd internal/cmd/gentypes
go build -o gentypes main.go
popd

./internal/cmd/gentypes/gentypes -objects=internal/cmd/gentypes/objects.yml

rm internal/cmd/gentypes/gentypes

```



## Overview

!/bin/bash
Script to perform code generation. This exists to overcome
the fact that go:generate doesn't really allow you to change directories

This file contains 14 lines of bash code.

## Detailed Analysis

No detailed analysis available.

## Related Files

No related files found.

## Usage & Examples

No usage examples found in source.

